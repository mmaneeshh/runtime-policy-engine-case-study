# Failure Handling Logic: Fail-Closed Architecture

   ## Overview
   The Runtime Policy Engine utilizes a "Fail-Closed" (or "Fail-Secure") strategy. In the event of a system error, timeout, or unhandled exception during policy evaluation, the engine defaults to a `DENY` decision.

   ## Rationale
   In a security-critical SaaS environment, it is safer to block legitimate traffic temporarily than to allow potentially malicious traffic to bypass security controls.

   ## Implementation Rules
   1. **Timeouts:** If the policy evaluation exceeds the defined threshold (e.g., 200ms), return `DENY`.
   2. **Schema Validation Errors:** If the input payload does not match the frozen JSON schema, return `DENY`.
   3. **Internal Exceptions:** Any unhandled 5xx errors within the engine logic result in a `DENY` response.
   4. **Telemetry:** All failures are logged with a specific `failure_category` (e.g., "TIMEOUT", "SCHEMA_MISMATCH", "INTERNAL_ERROR") to ensure the SOC team can audit and investigate the root cause.
