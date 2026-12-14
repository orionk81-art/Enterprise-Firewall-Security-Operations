# Sanitized test evidence
Source: operator-provided PowerShell output, December 13, 2026. IP addresses omitted; table is a transcription, not raw logs.

| Time | Action | Protocol | Source port | Destination port | Direction | PID |
|---|---|---|---|---|---|---|
| 19:41:26 | DROP | TCP/IPv6 | 59918 | 54321 | SEND | 15208 |
| 19:41:27 | DROP | TCP/IPv6 | 59919 | 54321 | SEND | 15208 |
| 19:41:27 | DROP | TCP/IPv4 | 59920 | 54321 | SEND | 15208 |
| 19:41:27 | DROP | TCP/IPv4 | 59921 | 54321 | SEND | 15208 |

| Test | Observed result |
|---|---|
| TCP 54321 | TcpTestSucceeded: False |
| ICMP | PingSucceeded: True; RTT 27 ms |
| TCP 443 | TcpTestSucceeded: True |
| Administrator check | True |
| Rule removal | No error displayed |
| Rule lookup after removal | No output |

Logging restoration not yet verified. No known-listener A/B test performed.
