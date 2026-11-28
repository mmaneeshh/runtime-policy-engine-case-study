# SIEM Use Cases (Splunk)

Assumes the policy engine's JSON logs are ingested into `index=policy_engine`. Field names are illustrative.

## 1. Spike in DENY decisions
`index=policy_engine decision=DENY | stats count by tenant_id, reason_code | where count > 20`
Why: repeated denials can mean probing or unauthorized-access attempts.

## 2. Fail-closed events
`index=policy_engine policy_evaluation_status=FAILED | timechart span=5m count by failure_category`
Why: a rise in ERROR or TIMEOUT means engine health problems, or an attack on availability.

## 3. FLAG decisions by detector
`index=policy_engine decision=FLAG | stats count by detection_details.source_detector, flag_action`
Why: shows which detection rules fire most, for tuning.

## 4. Noisy agent
`index=policy_engine decision=DENY | stats count by agent_id | where count > 10`
Why: one agent repeatedly denied is a candidate for investigation.

## 5. Trace one request
`index=policy_engine correlation_id="<id>"`
Why: follows a single request across the pipeline during triage.
