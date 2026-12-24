# Detection Engineering Portfolio (Detection-as-Code)

A structured collection of **Sigma detection rules**, **KQL hunting queries**, and **SOC triage playbooks** mapped to the **MITRE ATT&CK** framework. Each package follows a **Detection-as-Code** workflow focused on capturing high-signal attacker behavior while filtering out legitimate system noise.

## Repository Structure

Every technique is delivered as a standardized three-file package:

```text
├── rules/        # Vendor-agnostic Sigma rules (.yml)
├── queries/      # Microsoft Defender / Sentinel KQL hunting queries (.kql)
├── playbooks/    # SOC Tier-1/Tier-2 triage and containment guides (.md)
└── README.md
