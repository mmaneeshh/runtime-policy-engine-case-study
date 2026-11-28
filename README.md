# Pod B1: Runtime Security Policy Engine

**Role:** Team Lead | **Context:** CyAGen SaaS Platform (Module 3)

## 1. Executive Summary
This project is a centralized security engine designed to evaluate real-time SaaS requests against strict security policies. It ensures unauthorized access is blocked while generating forensic audit logs, acting as a critical control layer for the platform.

## 2. Architecture & Workflow
The engine intercepts incoming API requests and processes them through a strict validation pipeline:
1. **Input Validation:** Verifies the payload against frozen JSON schemas.
2. **Policy Evaluation:** Checks the request against active security rules.
3. **Decision Engine:** Returns a structured decision (`ALLOW`, `DENY`, or `FLAG`).
4. **Telemetry:** Logs the outcome and any failure categories for SIEM ingestion.

## 3. Key Security Implementations
*   **Fail-Closed Architecture:** In the event of a system error, timeout, or unhandled exception, the engine defaults to a `DENY` decision to prevent security bypasses.
*   **Audit Telemetry:** Structured logging of `policy_evaluation_status` and `failure_category` ensures the SOC team can audit and investigate root causes.
*   **Strict Schema Validation:** Utilizes frozen JSON contracts to prevent malformed payload attacks and ensure data integrity.

## 4. Technical Stack
*   **Language/Framework:** Python, FastAPI (Uvicorn)
*   **Infrastructure:** Docker, Docker Compose
*   **Validation:** JSON Schema (Draft-07)

## 5. Leadership & Coordination
As Team Lead for Module 3, I directed cross-functional alignment between Engineering, VAPT, and Forensics teams. I was responsible for finalizing Week 1 frozen contracts, defining API interfaces, and resolving technical blockers to ensure on-time delivery.
