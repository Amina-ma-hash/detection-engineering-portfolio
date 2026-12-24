# Triage Playbook: Inhibit System Recovery

- **Tactic:** Impact
- **Sigma Rule:** `rules/T1490-inhibit-system-recovery.yml`
- **Hunting Query:** `queries/T1490-inhibit-system-recovery-hunt.kql`
- **Severity:** High

## 1. Initial Triage (First 5 Minutes)
1. **Verify the source and timing:** Check the initiating process, user account, and timestamp. Was this run by a recognized IT administrator during scheduled maintenance, or from an unexpected user or process?
2. **Inspect the command line:** Review the full command parameters to confirm whether recovery points, backup catalogs, or boot recovery settings were actually modified or deleted.
3. **Check scope:** Search across other endpoints for the same command or initiating process to rule out broader activity.

## 2. Common False Positives
- Authorized IT administrators or backup/storage software performing planned maintenance or disk cleanup.

## 3. Escalation & Containment (If Malicious)
1. **Isolate the host immediately** to prevent potential encryption or lateral movement.
2. **Preserve evidence** (command line, parent process, account name, and file hashes) before remediation.
3. **Check for related activity:** Review recent file modifications, unusual network connections, and sibling hosts sharing the same account.
4. **Escalate to Incident Response** and verify offline/immutable backup availability.