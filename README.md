# Runtime Security Policy Engine (Case Study)

**Role:** Technical Lead | **Context:** SaaS platform internship project (Module 3)

> Sanitized case study written from my internship experience. It contains no proprietary code or internal data.

## 1. Executive Summary
A centralized security engine that evaluates real-time SaaS API requests against security policies. It blocks unauthorized access and generates forensic audit logs, acting as a critical control layer for the platform.

## 2. Architecture & Workflow
The engine intercepts incoming API requests and processes them through a strict validation pipeline:
1. **Input Validation:** verifies the payload against frozen JSON schemas.
2. **Policy Evaluation:** checks the request against active security rules.
3. **Decision Engine:** returns a structured decision (`ALLOW`, `DENY` or `FLAG`).
4. **Telemetry:** logs the outcome and any failure categories for SIEM ingestion.

```mermaid
flowchart LR
  A[API Request] --> B[Schema Validation]
  B -- invalid --> E[HTTP 400]
  B --> C[Policy Evaluation]
  C --> D{Decision}
  D --> F[ALLOW]
  D --> G[DENY]
  D --> H[FLAG]
  C -- error/timeout --> G
  F & G & H --> I[Audit Telemetry to SIEM]
```

## 3. Key Security Implementations
- **Fail-closed architecture:** on a system error, timeout or unhandled exception, the engine defaults to `DENY` to prevent security bypasses.
- **Audit telemetry:** structured logging of `policy_evaluation_status` and `failure_category` lets the SOC audit and investigate root causes.
- **Strict schema validation:** frozen JSON contracts prevent malformed-payload attacks and protect data integrity.

## 4. Technical Stack
- **Language/Framework:** Python, FastAPI (Uvicorn)
- **Infrastructure:** Docker, Docker Compose
- **Validation:** JSON Schema (Draft-07)

## 5. Leadership & Coordination
As Technical Lead for Module 3, I coordinated Engineering, VAPT and Forensics teams. I was responsible for finalizing the API contracts, defining interfaces and resolving technical blockers to keep delivery on time.

## 6. SOC Detection Use Cases
See [security-design/siem-use-cases.md](security-design/siem-use-cases.md) for example Splunk searches built on this telemetry.
