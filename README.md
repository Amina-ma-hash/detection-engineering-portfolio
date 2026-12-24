```

## Detection Coverage

| Technique ID | Name | MITRE Tactic | Severity | Sigma Rule | KQL Query | Triage Playbook |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T1059.001** | PowerShell (Encoded Command) | Execution | Medium | `rules/T1059.001-encoded-powershell.yml` | `queries/T1059.001-powershell-hunt.kql` | `playbooks/T1059.001-powershell-triage.md` |
| **T1110** | Brute Force | Credential Access | Medium | `rules/T1110-brute-force-logons.yml` | `queries/T1110-brute-force-hunt.kql` | `playbooks/T1110-brute-force-triage.md` |
| **T1053.005** | Scheduled Task Persistence | Persistence | Medium | `rules/T1053.005-scheduled-task-persistence.yml` | `queries/T1053.005-scheduled-task-hunt.kql` | `playbooks/T1053.005-scheduled-task-triage.md` |
| **T1547.001** | Registry Run Keys Persistence | Persistence, Privilege Escalation | Medium | `rules/T1547.001-registry-run-keys.yml` | `queries/T1547.001-registry-run-keys-hunt.kql` | `playbooks/T1547.001-registry-run-keys-triage.md` |
| **T1490** | Inhibit System Recovery | Impact | High | `rules/T1490-inhibit-system-recovery.yml` | `queries/T1490-inhibit-system-recovery-hunt.kql` | `playbooks/T1490-inhibit-system-recovery-triage.md` |

## Methodology

Each detection package is built around three core principles:
1. **Behavioral Logic:** Targeting suspicious command-line parameters, auto-start locations, or user-writable staging paths (e.g., `C:\Users\Public\`, `C:\ProgramData\`, `\Temp\`) rather than brittle static indicators.
2. **Noise Reduction:** Excluding expected administrative or signed application paths (e.g., `C:\Program Files\`) and documenting common false positives.
3. **Actionable Triage:** Pairing every detection rule with an investigation checklist, scope-checking steps, and containment guidance so analysts can respond consistently.

## Author
GitHub: `@Amina-ma-hash`

**Amna Ghaffar**  
GitHub: `@Amina-ma-hash`
