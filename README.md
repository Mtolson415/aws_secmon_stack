# AWS Security Monitoring Stack

**Architecture study · Monitoring** · [Continue to incident response](https://github.com/Mtolson415/AWS_Incident_Response_Automation)

How would you investigate a change to an AWS resource? Start with the recorded action, compare the resource configuration, then check for related findings.

| Question | Source | What to inspect |
| --- | --- | --- |
| Who made the change? | CloudTrail | Identity, event time and recorded API call |
| What changed? | AWS Config | Configuration history for the recorded resource |
| Did the activity trigger a detection? | GuardDuty | Finding type, severity and affected resource |
| Are other findings related? | Security Hub | Findings from enabled integrations for the same resource |

## Evidence to collect

A future lab should document the enabled event sources, capture a controlled change and compare its timestamp with the configuration history. Record any missing evidence. A configuration change alone does not guarantee a GuardDuty finding.

**Scope** · This repository documents a proposed monitoring design. It contains no deployed infrastructure or captured detection results.

[Documentation and options](docs/README.md) · [Risks and next steps](docs/PROJECT-REVIEW.md)

---

[Michael Tolson](https://github.com/Mtolson415) · [Portfolio](https://miketolson.com/)
