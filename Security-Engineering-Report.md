# Security engineering report
## Implementation
Windows Defender Firewall with Advanced Security; temporary rule LAB-SEC-001 - Block Outbound TCP 54321. Direction outbound; TCP; all local ports; remote port 54321; block; all profiles. Baseline policy exported before changes. Public profile logging enabled for dropped packets and successful connections.
## Validation
Test-NetConnection to example.com on 54321 returned False while ICMP succeeded (27 ms). Four matching outbound DROP events were recorded. TCP 443 returned True. The rule was subsequently removed and its absence verified.
## Limitations
No known listening service was used for an A/B test; the logs establish local packet drops, not exclusive attribution to the named rule. Logging restoration remains unconfirmed.
