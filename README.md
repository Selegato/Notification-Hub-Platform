# Notification Hub Platform

## Overview

The **Notification Hub Platform** is a modular, multi-tenant push notification system designed to reliably deliver high-volume marketing and transactional notifications across multiple brands.  
The platform was created to replace a legacy container-based solution that suffered from low delivery rates, lack of observability, limited scalability, and high operational costs.

The system was fully re-architected using a **serverless, event-driven architecture**, providing elastic scalability, end-to-end observability, delivery guarantees, and significant cost reduction.

---

## Role & Duration

- **Role:** Cloud Developer / Specialist  
- **Duration:** 1 month (June)

---

## Problem Statement

The existing push notification service was unable to reliably deliver notifications at scale.  
The business required support for approximately **1 million notifications per day**, with extreme traffic variability — from **~150k daily notifications** to peak spikes reaching **~14 million notifications in a single day** during campaigns.

The legacy system:
- Ran on ECS with static capacity
- Lacked structured logging, metrics, and alerts
- Had limited retry and failure-handling capabilities
- Incurred an average monthly cost of **~$1,100**
- Provided low delivery confidence and poor troubleshooting capabilities

---

## Goals & Requirements

The new platform was designed to:

- Support **multi-tenant and multi-brand** notification delivery
- Scale elastically according to business demand
- Provide **full observability and end-to-end traceability**
- Guarantee delivery with retries at every processing stage
- Operate **on-demand**, aligned with supermarket business hours
- Be modular and extensible for future capabilities
- Achieve a significantly lower operational cost than the legacy system

---

## High-Level Architecture

The platform follows a **serverless, event-driven microservices architecture**, where each processing stage is isolated into a dedicated service with a single responsibility.

Core architectural principles:
- Asynchronous processing using **Amazon SQS** as the backbone
- Loose coupling between stages via queues
- Explicit responsibility boundaries per microservice
- Built-in backpressure, retries, and DLQs
- Stateless compute using **AWS Lambda**

### Technology Stack

- **Ingress:** Amazon API Gateway, Amazon SQS  
- **Compute:** AWS Lambda  
- **Messaging:** Amazon SQS (with DLQs)  
- **Datastores:**  
  - SQL database (customer token lookup)  
  - NoSQL database (notification history and in-app visualization)  
- **Observability:** Amazon CloudWatch  
- **Push Provider:** Firebase Cloud Messaging (FCM)

---

## Ingress Models

The system supports multiple input sources, all normalized into a common internal message format.

### Internal Ingress
- Direct ingestion via **SQS**
- Used by internal systems
- Lambda validates and standardizes the payload

### External Ingress
- Batch ingestion via **API Gateway**
- API Gateway → SQS → Lambda
- Payload validation and normalization

Both ingress paths converge into the same downstream processing pipeline.

---

## Core Processing Pipeline

1. **Message Validation**  
   Incoming payloads are validated and normalized into a standardized internal format.

2. **Token Resolution**  
   Customer push tokens are retrieved from a SQL datastore.

3. **Notification Persistence**  
   Notifications are stored in a NoSQL datastore for in-app visualization and auditability.

4. **Token Eligibility Validation**  
   Tokens are evaluated to ensure they are potentially valid before delivery attempts.

5. **Notification Dispatch**  
   Notifications are dispatched to Firebase using a dedicated delivery service.
   - Authentication is optimized via a custom Lambda Layer
   - Tenant sessions are cached in-memory to avoid excessive authentication calls

6. **Failure Handling & Token Invalidation**  
   Invalid tokens detected via provider responses are flagged to prevent repeated failed delivery attempts.

---

## Main Flows

### Internal Flow

SQS → Validation Lambda → SQS → Token Lookup → SQS →  
Notification Persistence & Token Validation → SQS →  
Notification Dispatch → SQS → Token Invalidation (if required)

### External Flow

API Gateway (batch) → SQS → Validation Lambda → SQS →  
Token Lookup → SQS → Notification Persistence & Token Validation → SQS →  
Notification Dispatch → SQS → Token Invalidation (if required)

---

## External Integrations

- CRM systems
- Third-party campaign engines
- Cashback services
- Custom campaign platforms

---

## Data & Persistence Strategy

- **SQL datastore:** Customer token lookup and validation  
- **NoSQL datastore:** Notification history and in-app visualization  

This hybrid persistence model balances transactional integrity with high-performance reads for customer-facing applications.

---

## Scalability & Load Characteristics

- Highly variable workload driven by seasonality and marketing campaigns
- **Minimum daily volume:** ~150k notifications
- **Peak recorded volume:** ~14 million notifications/day
- Horizontal scalability enabled through serverless compute and queue-based buffering

---

## Cost Efficiency

- **Legacy system:** ~**$1,100/month** (ECS-based)
- **Current system:** ~**$75/month**
- Primary cost drivers: Amazon SQS and AWS Lambda

This represents a **cost reduction of over 90%**, while significantly improving delivery reliability and scalability.

> *All cost figures represent approximate monthly averages and have been anonymized.*

---

## Key Technical Decisions & Trade-offs

- **Serverless architecture:**  
  Chosen to align infrastructure usage with business operating hours, eliminating idle capacity during off-hours.

- **SQS as the core backbone:**  
  Provides buffering, retry handling, DLQs, and natural backpressure control between processing stages.

- **Microservice segmentation by responsibility:**  
  Improves fault isolation, scalability, and operational clarity.

- **Custom Lambda Layer for provider authentication:**  
  Reduces authentication latency and external API overhead.

- **Token invalidation strategy:**  
  Prevents repeated failed delivery attempts and unnecessary processing costs.

---

## Observability & Reliability

- Centralized structured logging across all services
- CloudWatch dashboards tracking:
  - Throughput
  - Error rates
  - Queue depth
- CloudWatch alarms for:
  - Processing latency
  - Failure rates
  - DLQ message accumulation

---

## Results & Impact

- **>90% reduction in infrastructure costs**
- Reliable delivery under extreme traffic spikes
- Full end-to-end observability
- Modular design enabling future feature expansion
- Improved operational confidence and faster incident resolution

---

## Disclaimer

All details presented here are anonymized and represent a sanitized version of a real enterprise system.  
No proprietary data, identifiers, or internal configurations are disclosed.
