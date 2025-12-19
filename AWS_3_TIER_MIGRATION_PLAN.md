# Helios RTB Engine: AWS 3-Tier Architecture Migration Plan

## Executive Summary

This document outlines the migration strategy from the current microservices-based Kubernetes architecture to a standard AWS 3-Tier architecture. The goal is to simplify operational complexity while maintaining scalability and performance for the Real-Time Bidding (RTB) engine.

---

## 1. Current Inventory Analysis

### 1.1 Microservices Overview

| Service | Language | Primary Business Logic | Database/Store | Communication |
|---------|----------|------------------------|----------------|---------------|
| **bid-request-handler** | Go | HTTP ingestion, Kafka publishing | None (stateless) | REST → Kafka |
| **user-profile-service** | Node.js/TypeScript | User profile management, gRPC server | Redis | gRPC |
| **bidding-logic-service** | Python | Bid decisioning, user enrichment | None (stateless) | Kafka → gRPC → Kafka |
| **auction-simulator** | Node.js | Auction execution, winner determination | None (stateless) | Kafka → Kafka |
| **analytics-service** | Python/Django | Data persistence, REST API, Kafka consumer | PostgreSQL | Kafka → REST |
| **advertiser-dashboard** | Next.js/React | Frontend UI for advertisers | None (calls Analytics API) | REST |

### 1.2 Data Flow Summary

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           CURRENT ARCHITECTURE                                   │
└─────────────────────────────────────────────────────────────────────────────────┘

HTTP Request                                                              
    │                                                                     
    ▼                                                                     
┌─────────────────┐    Kafka: bid_requests    ┌─────────────────────────┐
│ Bid Request     │ ─────────────────────────►│ Bidding Logic Service   │
│ Handler (Go)    │                           │ (Python)                │
└─────────────────┘                           └───────────┬─────────────┘
                                                          │ gRPC
                                                          ▼
                                              ┌─────────────────────────┐
                                              │ User Profile Service    │
                                              │ (Node.js/TypeScript)    │
                                              │ [Redis Backend]         │
                                              └─────────────────────────┘
                                                          │
                                              ┌───────────▼─────────────┐
                                              │ Kafka: bid_responses    │
                                              └───────────┬─────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────────┐
                                              │ Auction Simulator       │
                                              │ (Node.js)               │
                                              └───────────┬─────────────┘
                                                          │
                                              ┌───────────▼─────────────┐
                                              │ Kafka: auction_outcomes │
                                              └───────────┬─────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────────┐
                                              │ Analytics Service       │
                                              │ (Django + PostgreSQL)   │
                                              └───────────┬─────────────┘
                                                          │ REST API
                                                          ▼
                                              ┌─────────────────────────┐
                                              │ Advertiser Dashboard    │
                                              │ (Next.js)               │
                                              └─────────────────────────┘
```

### 1.3 Current Database Usage

| Service | Database | Data Stored |
|---------|----------|-------------|
| user-profile-service | **Redis** | User profiles (interests, demographics, locale) |
| analytics-service | **PostgreSQL** | Auction outcomes, bid history, analytics data |

### 1.4 Inter-Service Communication

| From | To | Protocol | Purpose |
|------|-----|----------|---------|
| bid-request-handler | Kafka | TCP | Publish bid requests |
| bidding-logic-service | Kafka | TCP | Consume bid requests, publish responses |
| bidding-logic-service | user-profile-service | gRPC | Get user profile for enrichment |
| auction-simulator | Kafka | TCP | Consume responses, publish outcomes |
| analytics-service | Kafka | TCP | Consume auction outcomes |
| advertiser-dashboard | analytics-service | REST | Fetch statistics and outcomes |

---

## 2. Consolidation Plan: 3-Tier Architecture

### 2.1 Target Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          AWS 3-TIER ARCHITECTURE                                 │
└─────────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────────────────┐
                              │     PRESENTATION TIER       │
                              │  ─────────────────────────  │
                              │  • S3 (Static Assets)       │
                              │  • CloudFront (CDN)         │
                              │  • ALB (API Routing)        │
                              └──────────────┬──────────────┘
                                             │
                              ┌──────────────▼──────────────┐
                              │     APPLICATION TIER        │
                              │  ─────────────────────────  │
                              │  • EC2/ECS Fargate          │
                              │  • Consolidated Python API  │
                              │  • All business logic       │
                              └──────────────┬──────────────┘
                                             │
                              ┌──────────────▼──────────────┐
                              │        DATA TIER            │
                              │  ─────────────────────────  │
                              │  • RDS PostgreSQL           │
                              │  • ElastiCache Redis        │
                              │  • (Optional) SQS           │
                              └─────────────────────────────┘
```

### 2.2 Service Consolidation Strategy

#### 2.2.1 What Becomes Internal Function Calls

| Original Service | Consolidation Strategy | Reason |
|------------------|------------------------|--------|
| **user-profile-service** | Internal Python module | Simple CRUD operations; gRPC overhead unnecessary when co-located |
| **bidding-logic-service** | Internal Python module | Core business logic; direct function calls reduce latency |
| **auction-simulator** | Internal Python module | Auction logic is lightweight; no need for separate process |

#### 2.2.2 What Remains as API Endpoints

| Original Service | Remains As | Reason |
|------------------|------------|--------|
| **bid-request-handler** | REST API endpoint (`POST /api/v1/bids`) | External entry point for bid requests |
| **analytics-service** | REST API endpoints (`/api/v1/outcomes/*`) | External data access for dashboard |
| **advertiser-dashboard** | Static SPA on S3/CloudFront | Frontend needs to be publicly accessible |

### 2.3 Consolidated Application Structure

```
helios-consolidated-api/
├── app/
│   ├── __init__.py
│   ├── main.py                    # FastAPI/Django application entry
│   ├── config.py                  # Environment configuration
│   │
│   ├── api/                       # REST API Layer (External)
│   │   ├── __init__.py
│   │   ├── v1/
│   │   │   ├── bids.py           # POST /api/v1/bids (was bid-request-handler)
│   │   │   ├── outcomes.py       # GET /api/v1/outcomes/* (was analytics-service)
│   │   │   ├── statistics.py     # GET /api/v1/stats/* 
│   │   │   └── health.py         # GET /healthz
│   │
│   ├── services/                  # Business Logic Layer (Internal Functions)
│   │   ├── __init__.py
│   │   ├── user_profile.py       # Was: user-profile-service (gRPC)
│   │   ├── bidding_logic.py      # Was: bidding-logic-service
│   │   ├── auction_engine.py     # Was: auction-simulator
│   │   └── analytics.py          # Was: analytics-service (Kafka consumer)
│   │
│   ├── models/                    # Database Models
│   │   ├── __init__.py
│   │   ├── auction_outcome.py    # PostgreSQL model
│   │   └── user_profile.py       # Redis-backed model
│   │
│   ├── repositories/              # Data Access Layer
│   │   ├── __init__.py
│   │   ├── postgres_repo.py      # PostgreSQL operations
│   │   └── redis_repo.py         # Redis operations
│   │
│   └── utils/
│       ├── __init__.py
│       ├── logging.py            # Structured JSON logging
│       └── metrics.py            # Prometheus metrics (optional)
│
├── Dockerfile
├── requirements.txt
├── docker-compose.yml            # Local development
└── alembic/                      # Database migrations
    └── versions/
```

### 2.4 Code Transformation Examples

#### Before (gRPC call across services):
```python
# bidding-logic-service/src/main.py
def get_user_profile(stub, user_id):
    request = user_profile_pb2.GetUserProfileRequest(user_id=user_id)
    response = stub.GetUserProfile(request, timeout=2.0)
    return MessageToDict(response.profile)
```

#### After (Internal function call):
```python
# app/services/bidding_logic.py
from app.services.user_profile import get_user_profile

async def process_bid_request(bid_request: BidRequest) -> BidResponse:
    # Direct function call instead of gRPC
    user_profile = await get_user_profile(bid_request.user_id)
    bid_price = calculate_bid_price(user_profile)
    return BidResponse(...)
```

### 2.5 Synchronous vs Asynchronous Processing Decision

| Current Flow | Recommendation | Reason |
|-------------|----------------|--------|
| Kafka `bid_requests` → `bid_responses` | **Replace with sync API** | Sub-100ms latency requirement; HTTP request-response is simpler |
| Kafka `bid_responses` → `auction_outcomes` | **Replace with sync processing** | Auction happens immediately after bid calculation |
| Kafka `auction_outcomes` → PostgreSQL | **Keep async with SQS** (Optional) | Decouples storage from request path; allows spike handling |

#### Recommended Processing Flow:
```
POST /api/v1/bids
    │
    ▼
┌─────────────────────────────────────────────────────┐
│              SYNCHRONOUS PIPELINE                   │
│  ─────────────────────────────────────────────────  │
│  1. Validate bid request                            │
│  2. Fetch user profile (Redis)                      │
│  3. Calculate bid price (bidding logic)             │
│  4. Execute auction (auction engine)                │
│  5. Return response immediately                     │
└───────────────────────────┬─────────────────────────┘
                            │
                            ▼ (async, non-blocking)
                    ┌───────────────────┐
                    │   SQS Queue       │
                    │ (auction_outcomes)│
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │  Lambda/Worker    │
                    │  → PostgreSQL     │
                    └───────────────────┘
```

---

## 3. AWS Infrastructure Design

### 3.1 Presentation Tier

#### 3.1.1 S3 + CloudFront (Frontend)

```yaml
# Advertiser Dashboard Static Hosting
S3 Bucket:
  Name: helios-advertiser-dashboard-{env}
  Configuration:
    - Static website hosting: Enabled
    - Public access: Blocked (via CloudFront OAI)
    - Versioning: Enabled
    - Encryption: AES-256

CloudFront Distribution:
  Origin: S3 bucket (helios-advertiser-dashboard-{env})
  Origin Access Identity: Yes (restrict S3 access)
  Cache Policy: CachingOptimized
  Price Class: PriceClass_100 (US, Canada, Europe)
  SSL Certificate: ACM (*.helios.example.com)
  Custom Domain: dashboard.helios.example.com
  Default Root Object: index.html
  Error Pages:
    - 404 → /index.html (SPA routing)
    - 403 → /index.html
```

#### 3.1.2 Application Load Balancer (API)

```yaml
Application Load Balancer:
  Name: helios-api-alb
  Scheme: internet-facing
  Subnets: Public subnets (2 AZs minimum)
  Security Group: helios-alb-sg
    Inbound:
      - HTTPS (443) from 0.0.0.0/0
      - HTTP (80) from 0.0.0.0/0 (redirect to HTTPS)
  
  Listeners:
    - Port 443 (HTTPS):
        Certificate: ACM (api.helios.example.com)
        Default Action: Forward to helios-api-target-group
    - Port 80 (HTTP):
        Default Action: Redirect to HTTPS

  Target Group:
    Name: helios-api-target-group
    Protocol: HTTP
    Port: 8000
    Target Type: ip (for Fargate) or instance (for EC2)
    Health Check:
      Path: /healthz
      Interval: 30s
      Healthy Threshold: 2
      Unhealthy Threshold: 3
```

### 3.2 Application Tier

#### 3.2.1 Option A: ECS Fargate (Recommended)

```yaml
ECS Cluster:
  Name: helios-cluster
  Capacity Providers: FARGATE, FARGATE_SPOT

Task Definition:
  Family: helios-api
  CPU: 1024 (1 vCPU)
  Memory: 2048 (2 GB)
  Network Mode: awsvpc
  Execution Role: helios-ecs-execution-role
  Task Role: helios-ecs-task-role
  
  Container:
    Name: helios-api
    Image: {account}.dkr.ecr.{region}.amazonaws.com/helios-api:latest
    Port Mappings:
      - ContainerPort: 8000
        Protocol: tcp
    Environment Variables:
      - DATABASE_URL: "postgresql://..." (from Secrets Manager)
      - REDIS_URL: "redis://..." (from Secrets Manager)
      - AWS_REGION: ${AWS::Region}
    Secrets:
      - Name: DB_PASSWORD
        ValueFrom: arn:aws:secretsmanager:...:helios-db-credentials
    Log Configuration:
      LogDriver: awslogs
      Options:
        awslogs-group: /ecs/helios-api
        awslogs-region: ${AWS::Region}
        awslogs-stream-prefix: api

Service:
  Name: helios-api-service
  Cluster: helios-cluster
  Task Definition: helios-api
  Desired Count: 2
  Launch Type: FARGATE
  Platform Version: LATEST
  Network Configuration:
    Subnets: Private subnets
    Security Groups: helios-api-sg
    Assign Public IP: DISABLED
  Load Balancer:
    Target Group: helios-api-target-group
    Container Name: helios-api
    Container Port: 8000

Auto Scaling:
  Min Capacity: 2
  Max Capacity: 10
  Scaling Policies:
    - Target Tracking: CPU Utilization = 70%
    - Target Tracking: Request Count Per Target = 1000
```

#### 3.2.2 Option B: EC2 Auto Scaling Group

```yaml
Launch Template:
  Name: helios-api-lt
  AMI: Amazon Linux 2023 / ECS-Optimized
  Instance Type: t3.medium (or c6i.large for production)
  Key Pair: helios-key
  Security Group: helios-api-sg
  IAM Instance Profile: helios-ec2-profile
  User Data: |
    #!/bin/bash
    yum update -y
    amazon-linux-extras install docker -y
    systemctl start docker
    docker pull ${ECR_REPO}/helios-api:latest
    docker run -d -p 8000:8000 \
      -e DATABASE_URL=... \
      -e REDIS_URL=... \
      ${ECR_REPO}/helios-api:latest

Auto Scaling Group:
  Name: helios-api-asg
  Launch Template: helios-api-lt
  Min Size: 2
  Max Size: 10
  Desired Capacity: 2
  VPC Zone Identifier: Private subnets
  Target Group ARNs: helios-api-target-group
  Health Check Type: ELB
  Health Check Grace Period: 300

Scaling Policies:
  Scale Out:
    Metric: CPUUtilization > 70%
    Cooldown: 300s
    Adjustment: +2 instances
  Scale In:
    Metric: CPUUtilization < 30%
    Cooldown: 600s
    Adjustment: -1 instance
```

### 3.3 Data Tier

#### 3.3.1 RDS PostgreSQL (Replacing PostgreSQL container)

```yaml
RDS Instance:
  Identifier: helios-db
  Engine: postgres
  Engine Version: 15.4
  Instance Class: db.t3.medium (dev) / db.r6g.large (prod)
  Allocated Storage: 100 GB
  Storage Type: gp3
  Multi-AZ: true (production)
  
  Database:
    Name: helios_analytics
    Master Username: helios_admin
    Master Password: (from Secrets Manager)
  
  Network:
    VPC: helios-vpc
    Subnet Group: helios-db-subnet-group (private subnets)
    Security Group: helios-db-sg
    Publicly Accessible: false
  
  Backup:
    Retention Period: 7 days
    Backup Window: 03:00-04:00 UTC
    Copy Tags to Snapshots: true
  
  Monitoring:
    Enhanced Monitoring: Enabled (60s granularity)
    Performance Insights: Enabled
    CloudWatch Logs: postgresql, upgrade

Security Group (helios-db-sg):
  Inbound:
    - PostgreSQL (5432) from helios-api-sg
```

#### 3.3.2 ElastiCache Redis (Replacing Redis container)

```yaml
ElastiCache Cluster:
  Cluster Name: helios-redis
  Engine: redis
  Engine Version: 7.0
  Node Type: cache.t3.medium (dev) / cache.r6g.large (prod)
  Number of Nodes: 2 (cluster mode disabled)
  
  Network:
    VPC: helios-vpc
    Subnet Group: helios-cache-subnet-group (private subnets)
    Security Group: helios-redis-sg
  
  Configuration:
    Parameter Group: default.redis7
    Maintenance Window: sun:05:00-sun:06:00 UTC
    Snapshot Retention: 5 days
    Automatic Failover: Enabled (production)

Security Group (helios-redis-sg):
  Inbound:
    - Redis (6379) from helios-api-sg
```

#### 3.3.3 Database Migration Strategy

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    DATABASE-PER-SERVICE → TIERED DATA LAYER                     │
└─────────────────────────────────────────────────────────────────────────────────┘

BEFORE (Microservices):
┌─────────────────┐     ┌─────────────────┐
│ user-profile-   │     │ analytics-      │
│ service         │     │ service         │
└────────┬────────┘     └────────┬────────┘
         │                       │
         ▼                       ▼
┌─────────────────┐     ┌─────────────────┐
│     Redis       │     │   PostgreSQL    │
│ (user profiles) │     │  (analytics)    │
└─────────────────┘     └─────────────────┘

AFTER (Tiered):
┌─────────────────────────────────────────┐
│        Consolidated Application         │
│  (helios-api)                           │
└────────────────┬────────────────────────┘
                 │
      ┌──────────┴──────────┐
      │                     │
      ▼                     ▼
┌───────────────┐   ┌───────────────────┐
│ ElastiCache   │   │ RDS PostgreSQL    │
│ Redis         │   │                   │
│               │   │ Tables:           │
│ Keys:         │   │ • auction_outcomes│
│ • user:{id}   │   │ • daily_stats     │
│               │   │ • user_profiles   │ ◄── Optional: move to Postgres
└───────────────┘   └───────────────────┘
```

##### Migration Steps:

1. **PostgreSQL Migration:**
   ```sql
   -- Existing schema from analytics-service (no change needed)
   -- AuctionOutcome table remains the same
   
   -- Optional: Add user_profiles table for persistence
   CREATE TABLE user_profiles (
       user_id VARCHAR(255) PRIMARY KEY,
       locale VARCHAR(10),
       interests JSONB DEFAULT '[]',
       demographics JSONB DEFAULT '{}',
       created_at TIMESTAMP DEFAULT NOW(),
       updated_at TIMESTAMP DEFAULT NOW()
   );
   
   -- Add indexes for common queries
   CREATE INDEX idx_auction_outcomes_user_id ON auction_outcomes(user_id);
   CREATE INDEX idx_auction_outcomes_timestamp ON auction_outcomes(timestamp);
   CREATE INDEX idx_auction_outcomes_win_status ON auction_outcomes(win_status);
   ```

2. **Redis Migration:**
   ```
   # Export existing Redis data
   redis-cli --rdb /backup/dump.rdb
   
   # Import to ElastiCache
   aws s3 cp /backup/dump.rdb s3://helios-backups/redis/
   # Use ElastiCache import from S3
   ```

3. **Data Sync Strategy:**
   - Phase 1: Run both old and new systems in parallel
   - Phase 2: Dual-write to both databases
   - Phase 3: Switch reads to new system
   - Phase 4: Stop writes to old system
   - Phase 5: Decommission old databases

### 3.4 Networking (VPC Structure)

```yaml
VPC:
  Name: helios-vpc
  CIDR: 10.0.0.0/16
  Enable DNS Hostnames: true
  Enable DNS Support: true

Internet Gateway:
  Name: helios-igw
  Attached to: helios-vpc

NAT Gateways:
  - Name: helios-nat-az1
    Subnet: helios-public-subnet-az1
    Elastic IP: Allocated
  - Name: helios-nat-az2
    Subnet: helios-public-subnet-az2
    Elastic IP: Allocated

Subnets:
  Public Subnets (for ALB, NAT Gateway):
    - Name: helios-public-subnet-az1
      CIDR: 10.0.1.0/24
      AZ: us-east-1a
      Route Table: helios-public-rt
    - Name: helios-public-subnet-az2
      CIDR: 10.0.2.0/24
      AZ: us-east-1b
      Route Table: helios-public-rt

  Private Subnets (for App Tier):
    - Name: helios-private-app-subnet-az1
      CIDR: 10.0.10.0/24
      AZ: us-east-1a
      Route Table: helios-private-rt-az1
    - Name: helios-private-app-subnet-az2
      CIDR: 10.0.11.0/24
      AZ: us-east-1b
      Route Table: helios-private-rt-az2

  Private Subnets (for Data Tier):
    - Name: helios-private-data-subnet-az1
      CIDR: 10.0.20.0/24
      AZ: us-east-1a
      Route Table: helios-private-rt-az1
    - Name: helios-private-data-subnet-az2
      CIDR: 10.0.21.0/24
      AZ: us-east-1b
      Route Table: helios-private-rt-az2

Route Tables:
  Public Route Table (helios-public-rt):
    Routes:
      - 0.0.0.0/0 → Internet Gateway
      - 10.0.0.0/16 → local
  
  Private Route Table AZ1 (helios-private-rt-az1):
    Routes:
      - 0.0.0.0/0 → NAT Gateway (AZ1)
      - 10.0.0.0/16 → local
  
  Private Route Table AZ2 (helios-private-rt-az2):
    Routes:
      - 0.0.0.0/0 → NAT Gateway (AZ2)
      - 10.0.0.0/16 → local
```

#### Network Diagram:

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                  VPC: 10.0.0.0/16                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        PUBLIC SUBNETS                                    │   │
│  │                                                                          │   │
│  │   ┌─────────────────────┐        ┌─────────────────────┐                │   │
│  │   │ 10.0.1.0/24 (AZ1)   │        │ 10.0.2.0/24 (AZ2)   │                │   │
│  │   │                     │        │                     │                │   │
│  │   │  ┌─────────────┐   │        │   ┌─────────────┐   │                │   │
│  │   │  │     ALB     │   │        │   │     ALB     │   │                │   │
│  │   │  └─────────────┘   │        │   └─────────────┘   │                │   │
│  │   │  ┌─────────────┐   │        │   ┌─────────────┐   │                │   │
│  │   │  │ NAT Gateway │   │        │   │ NAT Gateway │   │                │   │
│  │   │  └─────────────┘   │        │   └─────────────┘   │                │   │
│  │   └─────────────────────┘        └─────────────────────┘                │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                       │                                         │
│                              ┌────────┴────────┐                               │
│                              │  Internet GW    │                               │
│                              └────────┬────────┘                               │
│                                       │                                         │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                     PRIVATE SUBNETS (APP TIER)                           │   │
│  │                                                                          │   │
│  │   ┌─────────────────────┐        ┌─────────────────────┐                │   │
│  │   │ 10.0.10.0/24 (AZ1)  │        │ 10.0.11.0/24 (AZ2)  │                │   │
│  │   │                     │        │                     │                │   │
│  │   │  ┌─────────────┐   │        │   ┌─────────────┐   │                │   │
│  │   │  │ ECS Fargate │   │        │   │ ECS Fargate │   │                │   │
│  │   │  │  (Task 1)   │   │        │   │  (Task 2)   │   │                │   │
│  │   │  └─────────────┘   │        │   └─────────────┘   │                │   │
│  │   └─────────────────────┘        └─────────────────────┘                │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                       │                                         │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                    PRIVATE SUBNETS (DATA TIER)                           │   │
│  │                                                                          │   │
│  │   ┌─────────────────────┐        ┌─────────────────────┐                │   │
│  │   │ 10.0.20.0/24 (AZ1)  │        │ 10.0.21.0/24 (AZ2)  │                │   │
│  │   │                     │        │                     │                │   │
│  │   │  ┌─────────────┐   │        │   ┌─────────────┐   │                │   │
│  │   │  │RDS Primary  │   │        │   │RDS Standby  │   │                │   │
│  │   │  └─────────────┘   │        │   └─────────────┘   │                │   │
│  │   │  ┌─────────────┐   │        │   ┌─────────────┐   │                │   │
│  │   │  │ElastiCache  │   │        │   │ElastiCache  │   │                │   │
│  │   │  │  Primary    │   │        │   │  Replica    │   │                │   │
│  │   │  └─────────────┘   │        │   └─────────────┘   │                │   │
│  │   └─────────────────────┘        └─────────────────────┘                │   │
│  └─────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 3.5 Security Groups Summary

```yaml
Security Groups:

  helios-alb-sg:
    Description: "ALB security group"
    Inbound:
      - Type: HTTPS, Port: 443, Source: 0.0.0.0/0
      - Type: HTTP, Port: 80, Source: 0.0.0.0/0
    Outbound:
      - Type: All Traffic, Destination: 0.0.0.0/0

  helios-api-sg:
    Description: "Application tier security group"
    Inbound:
      - Type: Custom TCP, Port: 8000, Source: helios-alb-sg
    Outbound:
      - Type: PostgreSQL, Port: 5432, Destination: helios-db-sg
      - Type: Redis, Port: 6379, Destination: helios-redis-sg
      - Type: HTTPS, Port: 443, Destination: 0.0.0.0/0  # AWS APIs

  helios-db-sg:
    Description: "RDS security group"
    Inbound:
      - Type: PostgreSQL, Port: 5432, Source: helios-api-sg
    Outbound:
      - Type: None (no outbound needed)

  helios-redis-sg:
    Description: "ElastiCache security group"
    Inbound:
      - Type: Redis, Port: 6379, Source: helios-api-sg
    Outbound:
      - Type: None (no outbound needed)
```

---

## 4. Deployment: Dockerized Application Tier

### 4.1 Consolidated Dockerfile

```dockerfile
# helios-consolidated-api/Dockerfile

# ============================================
# Stage 1: Build Stage
# ============================================
FROM python:3.12-slim as builder

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

# ============================================
# Stage 2: Production Stage
# ============================================
FROM python:3.12-slim as production

# Create non-root user (per copilot-instructions.md)
RUN groupadd -r helios && useradd -r -g helios helios

WORKDIR /app

# Install runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy wheels from builder and install
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels

# Copy application code
COPY --chown=helios:helios app/ ./app/
COPY --chown=helios:helios alembic/ ./alembic/
COPY --chown=helios:helios alembic.ini ./

# Switch to non-root user
USER helios

# Expose application port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -f http://localhost:8000/healthz || exit 1

# Environment variables (defaults, override in deployment)
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    APP_ENV=production

# Run application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

### 4.2 Requirements.txt

```txt
# helios-consolidated-api/requirements.txt

# Web Framework
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.3
pydantic-settings==2.1.0

# Database
sqlalchemy==2.0.25
asyncpg==0.29.0
alembic==1.13.1
psycopg2-binary==2.9.9

# Redis
redis==5.0.1
aioredis==2.0.1

# AWS SDK
boto3==1.34.25
aioboto3==12.3.0

# Observability
structlog==24.1.0
prometheus-client==0.19.0

# HTTP Client (for optional external calls)
httpx==0.26.0

# Testing
pytest==7.4.4
pytest-asyncio==0.23.3
httpx==0.26.0
```

### 4.3 docker-compose.yml (Local Development)

```yaml
# helios-consolidated-api/docker-compose.yml
version: '3.8'

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
      target: production
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://helios:admin@postgres:5432/helios_analytics
      - REDIS_URL=redis://redis:6379/0
      - APP_ENV=development
      - DEBUG=true
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    volumes:
      - ./app:/app/app:ro  # Hot reload in development

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: helios_analytics
      POSTGRES_USER: helios
      POSTGRES_PASSWORD: admin
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U helios"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

### 4.4 AWS Deployment Commands

```bash
# 1. Build and push to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${AWS_ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com

docker build -t helios-api:latest .
docker tag helios-api:latest ${AWS_ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/helios-api:latest
docker push ${AWS_ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com/helios-api:latest

# 2. Update ECS service
aws ecs update-service \
  --cluster helios-cluster \
  --service helios-api-service \
  --force-new-deployment

# 3. Deploy frontend to S3
cd advertiser-dashboard
npm run build
aws s3 sync out/ s3://helios-advertiser-dashboard-prod/ --delete

# 4. Invalidate CloudFront cache
aws cloudfront create-invalidation \
  --distribution-id ${CLOUDFRONT_DIST_ID} \
  --paths "/*"
```

---

## 5. Implementation Roadmap

### Phase 1: Infrastructure Setup (Week 1-2)
- [ ] Create VPC and networking components
- [ ] Provision RDS PostgreSQL
- [ ] Provision ElastiCache Redis
- [ ] Set up ECR repository
- [ ] Configure IAM roles and policies

### Phase 2: Application Consolidation (Week 2-4)
- [ ] Create consolidated Python application
- [ ] Port user-profile-service logic
- [ ] Port bidding-logic-service logic
- [ ] Port auction-simulator logic
- [ ] Port analytics-service REST APIs
- [ ] Write unit and integration tests

### Phase 3: Data Migration (Week 4-5)
- [ ] Set up database schemas in RDS
- [ ] Migrate PostgreSQL data
- [ ] Migrate Redis data to ElastiCache
- [ ] Verify data integrity

### Phase 4: Deployment (Week 5-6)
- [ ] Deploy consolidated API to ECS Fargate
- [ ] Configure ALB and target groups
- [ ] Deploy frontend to S3/CloudFront
- [ ] Set up monitoring and alerts

### Phase 5: Cutover & Validation (Week 6-7)
- [ ] Run parallel systems
- [ ] Gradual traffic shift
- [ ] Performance validation
- [ ] Decommission old infrastructure

---

## 6. Cost Comparison Estimate

| Component | Current (K8s) | AWS 3-Tier |
|-----------|---------------|------------|
| Compute | 6+ pods × node cost | 2× t3.medium ECS tasks (~$60/mo) |
| Database | Self-managed PostgreSQL | RDS db.t3.medium (~$50/mo) |
| Cache | Self-managed Redis | ElastiCache cache.t3.micro (~$25/mo) |
| Messaging | Self-managed Kafka | Eliminated (sync) or SQS (~$5/mo) |
| Load Balancing | Traefik (included) | ALB (~$20/mo + LCU) |
| CDN | N/A | CloudFront (~$10/mo) |
| **Total Estimate** | Variable | **~$170-250/month** (dev/small prod) |

---

## 7. Summary

This migration transforms your 6-service Kubernetes microservices architecture into a streamlined AWS 3-tier architecture:

1. **Presentation Tier**: S3 + CloudFront for the Next.js dashboard, ALB for API routing
2. **Application Tier**: Single consolidated Python/FastAPI application on ECS Fargate
3. **Data Tier**: RDS PostgreSQL + ElastiCache Redis in private subnets

**Key Benefits:**
- Reduced operational complexity (1 service vs 6)
- Lower latency (sync processing vs Kafka)
- Managed infrastructure (RDS, ElastiCache, ECS)
- Simplified deployment pipeline
- Cost optimization potential

**Trade-offs:**
- Less independent scaling per function
- Tighter coupling of business logic
- Migration effort required
