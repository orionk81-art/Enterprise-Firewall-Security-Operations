# Enterprise Firewall Security Operations
**Ryan Speed | Personal hands-on Windows endpoint security lab | December 13, 2026**

## Objective
Implement a temporary outbound access control, investigate firewall telemetry, verify legitimate connectivity and remove the test rule using controlled change procedures.

![Lab architecture](Architecture.svg)

## Observed outcomes
- Exported baseline firewall policy.
- Configured outbound TCP block on remote port 54321 across all profiles.
- Enabled Public profile logging and resolved log access through elevated PowerShell.
- Observed four outbound DROP events: two IPv4 and two IPv6.
- Confirmed TCP 443 connectivity to example.com.
- Removed the temporary rule and verified no matching rule was returned.

## Documentation
- [Engineering report](Security-Engineering-Report.md)
- [SOC investigation](SOC-Investigation.md)
- [Change management](Change-Management.md)
- [Risk assessment](Risk-Assessment.md)
- [Executive summary](Executive-Summary.md)
- [Test evidence](Test-Evidence.md)

## Scope and limitations
Personal workstation lab, not a production enterprise deployment. No controlled before/after test against a known listening service on port 54321 was performed. Logs confirm local firewall drops but do not identify the exact rule by name. Original logging settings restoration is pending confirmation. IP addresses and raw policy exports are excluded for privacy.
