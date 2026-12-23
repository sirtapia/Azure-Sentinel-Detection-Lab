# Azure Sentinel Detection & Automated Response Lab

A cloud SOC lab I built in October 2026. Microsoft Sentinel collected logs from Windows and Linux VMs in Azure, custom KQL rules detected attacks I simulated, and a Logic Apps playbook isolated the compromised host.

> **Status:** I have since deleted the Azure environment, and I did not export the original rules or playbook. The queries in `detections/` are rebuilt from the detection logic I remember. They are not the originals and have not been run against a live workspace since the rebuild.

## Architecture

```mermaid
flowchart LR
    A[Simulated attacks] --> B[Windows Server VM]
    A --> C[Windows 10/11 VM]
    A --> D[Linux VM]
    B --> E[Microsoft Sentinel]
    C --> E
    D --> E
    E --> F[Custom KQL rules]
    F --> G[Logic Apps playbook]
    G --> H[Host isolated with Defender for Endpoint]
```

| Component | Purpose |
|-----------|---------|
| **Windows Server, Windows 10/11 and Linux VMs** | Monitored machines and attack targets |
| **Microsoft Sentinel** | Central log monitoring and alerting |
| **KQL detection rules** | Flag attacker behavior, mapped to MITRE ATT&CK |
| **Logic Apps playbook** | Automates the response |
| **Microsoft Defender for Endpoint** | Isolates the compromised host |

## Detections

| Detection | MITRE ATT&CK | Rebuilt query |
|-----------|--------------|---------------|
| Failed login brute force (Windows) | [T1110](https://attack.mitre.org/techniques/T1110/) Brute Force | [brute-force-windows.kql](detections/brute-force-windows.kql) |
| Failed login brute force (Linux) | [T1110](https://attack.mitre.org/techniques/T1110/) Brute Force | [brute-force-linux.kql](detections/brute-force-linux.kql) |
| Suspicious PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) PowerShell | [suspicious-powershell.kql](detections/suspicious-powershell.kql) |
| New account or admin group change | [T1136](https://attack.mitre.org/techniques/T1136/) Create Account, [T1098](https://attack.mitre.org/techniques/T1098/) Account Manipulation | [new-account-or-admin.kql](detections/new-account-or-admin.kql) |

The time windows and thresholds are starting points. Tune them to the environment.

**Data the queries expect:**

- Windows Security events in the `SecurityEvent` table
- Linux authentication logs in the `Syslog` table
- Process creation auditing (event 4688) with command-line logging turned on, for the PowerShell query

## Thought process

**Why these three detections.** They cover different stages of a common attack: getting in (brute force), running code (PowerShell) and keeping access (new accounts or admin rights). If one rule misses the attacker, a later one still has a chance.

**Failed login brute force.** One failed login is normal. Many from the same address in a few minutes is not. The query groups failures by source and time window, so it flags the pattern instead of every typo. The tradeoff is that slow attempts, or attempts spread over many addresses, can stay under the threshold.

**Suspicious PowerShell.** Admins use PowerShell every day, so alerting on all of it would be noise. The query looks for encoded commands and download-and-run patterns, which attackers use to hide or fetch code. Some legitimate tools also use encoded commands, so results still need review.

**New account or admin.** An attacker with access often creates an account or joins an admin group to keep it. These events are rare on a small network, so each one is worth checking against a known change.

**Why isolate the host.** Isolation limits spread while the machine stays on, so evidence is still there to investigate. Automating it removes the wait for a person to react. The risk is a false positive taking down a healthy machine.

## Automated response

The Logic Apps playbook used Microsoft Defender for Endpoint to isolate the compromised host. Isolation cuts the machine off from the network while keeping its connection to Defender, so it can still be investigated.

## Testing

I simulated attacks against my own VMs to test the detections and the response.

## What I would do differently

- Export the analytics rules and playbook as ARM templates and keep them in Git from the start
- Save screenshots and incident records before deleting the environment
- Require approval before isolating critical servers, because a false positive could cause an outage

## Author

- GitHub: [@sirtapia](https://github.com/sirtapia)
- LinkedIn: [Cristian Tapia](https://www.linkedin.com/in/cristiantap/)
