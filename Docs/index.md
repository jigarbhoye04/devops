# AWS Migration Documentation

This branch contains architecture documentation for migrating the Helios RTB Engine from a microservices-based Kubernetes deployment to a standard AWS 3-Tier architecture.

## Documents

| Document | Description |
|----------|-------------|
| [AWS_3_TIER_ARCHITECTURE.md](AWS_3_TIER_ARCHITECTURE.md) | Architecture diagrams and visual designs for the AWS 3-tier setup |
| [AWS_3_TIER_MIGRATION_PLAN.md](AWS_3_TIER_MIGRATION_PLAN.md) | Detailed migration plan with implementation steps and code scaffolding |

## Overview

**Current State:** 6 microservices on Kubernetes with Kafka messaging  
**Target State:** Consolidated 3-tier architecture on AWS

### Architecture Summary

```
┌─────────────────────────────────────────────────────┐
│              PRESENTATION TIER                       │
│  Route 53 → CloudFront → S3 (Dashboard)             │
│  Route 53 → ALB (API)                               │
├─────────────────────────────────────────────────────┤
│              APPLICATION TIER                        │
│  ECS Fargate (Consolidated Helios API)              │
│  Auto Scaling: 2-10 tasks                           │
├─────────────────────────────────────────────────────┤
│                 DATA TIER                            │
│  RDS PostgreSQL (Multi-AZ)                          │
│  ElastiCache Redis (Cluster)                        │
└─────────────────────────────────────────────────────┘
```

## Quick Links

- **Architecture Diagrams:** [AWS_3_TIER_ARCHITECTURE.md](AWS_3_TIER_ARCHITECTURE.md)
- **Implementation Details:** [AWS_3_TIER_MIGRATION_PLAN.md](AWS_3_TIER_MIGRATION_PLAN.md)
