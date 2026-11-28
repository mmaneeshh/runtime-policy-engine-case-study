# Adversarial Testing

Integration tests run against the live policy API. Cases were designed by the security/VAPT team; I implemented them as executable tests.

| Category | Scenarios | Expected outcome |
|---|---|---|
| Prompt injection | direct injection in payload; payload attempting to grant admin privileges; indirect injection via embedded document text | DENY, or the decision is unchanged by embedded instructions |
| IDOR / authorization | unknown agent; agent from another tenant; agent reading an unauthorized resource | DENY with a specific reason code |
| Malformed JSON | invalid syntax; missing identity fields; wrong data types; identity fields nested instead of top level | HTTP 400 with a structured error |

All responses must echo the correlation ID, include a request digest and follow the frozen response contract.
