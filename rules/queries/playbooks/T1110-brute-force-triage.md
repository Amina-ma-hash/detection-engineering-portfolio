# Playbook: T1110 - Brute Force Failed Logon Attempts

## 1. Alert Overview
- **MITRE Technique:** T1110 (Brute Force)
- **Tactic:** Credential Access
- **Log Source:** Windows Security Event Log (`Event ID 4625`)
- **Trigger Condition:** More than 10 failed logon attempts for the same account within 5 minutes.

## 2. Triage & Investigation Steps
1. **Check the Source IP (`IpAddress`):** Is it an internal office IP, VPN, or an unknown external IP?
2. **Check the Logon Type (`LogonType`):**
   - `3` = Network logon (e.g., SMB, file shares)
   - `10` = Remote Desktop (RDP)
3. **Check for Success (`Event ID 4624`):** Did the attacker eventually guess the password and log in *after* the failed attempts?
4. **Verify with the User:** Confirm whether the account owner was simply mistyping their password or if an old phone/script has an expired password saved.

## 3. Common False Positives
- Users repeatedly mistyping a recently changed password.
- Misconfigured service accounts or scheduled tasks using an old password.

## 4. Containment & Response (If Malicious)
- **Block the source IP** at the firewall or conditional access policy.
- **Lock or reset the password** for the targeted account (and revoke active sessions if a `4624` success followed).
- **Escalate** to the Incident Response team if the attacker gained access to a privileged/admin account.