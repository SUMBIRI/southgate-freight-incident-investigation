# Southgate Freight: Incident Investigation

A training-exercise investigation of an account takeover and a remote-access intrusion at Southgate Freight. It was a team project, and I worked on all parts of it.

## What happened

1. **MFA flooding:** repeated sign-in prompts were sent to a finance officer until one was approved.
2. **Data exposure:** an anonymous, never-expiring link was created on the customer contracts folder. At least 62 contract files were downloaded.
3. **Fake IT support call:** a manager was persuaded to install a remote-control tool.
4. **Possible data theft:** the laptop explored the finance share and sent about 300 MB to a file-sharing site (medium confidence on the contents).

It is not proven that the two incidents were carried out by the same attacker.

## What the project covers

- Asset register, data classification and top five business risks
- Incident timeline separating fact from inference, mapped to MITRE ATT&CK
- Vulnerability ranking based on real exposure, not CVSS alone
- One fix (MFA number matching), verified in a practice lab
- A Python detection rule for MFA flooding followed by approval
- Containment, recovery and a tiered control plan

## Detection results

The rule alerts when a user has 5 or more denied or unanswered prompts in the 30 minutes before an approval.

| Version | Minimum failures | Alerts | False positives | Precision | Recall |
|---|---|---|---|---|---|
| 1 | 1 | 4 | 3 | 0.25 | 1.0 |
| 2 | 5 | 1 | 0 | 1.0 | 1.0 |

**Limitations:** it was tuned on a single small log. It misses floods of fewer than 5 prompts, slow floods and stolen session tokens.

## Tools and skills

Python, log analysis (identity, cloud, endpoint, DNS and firewall), MITRE ATT&CK, incident response, risk assessment.

## What I learned

I Learnt that a cybersecurity analyst should not conclude that a suspicious alert is threat until proven otherwise with evidence.
Also, I Learnt that not all action that raises an alarm is considered harmful, some might be red herring which might tend to distract a person from the main malicious attack. So in order to avoid being at a loss all alert to be thoroughly investigated with evidence before concluding such alert is malicious. 
