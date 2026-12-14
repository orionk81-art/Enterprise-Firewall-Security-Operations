# Risk assessment
Qualitative illustrative ratings for the lab.

| Risk | Initial rating | Mitigation | Status |
|---|---|---|---|
| Disruption to application using test port | Medium | Narrow port scope; temporary rule; removal | Rule removed |
| Loss of existing configuration | Medium | Export baseline; avoid editing existing rules | Backup reported successful |
| Exposure of personal network details | Medium | Redact IPs; exclude raw logs and policy export | Sanitized package |
| Excess logging or disk use | Low | Retain log size limit; restore original settings | Restoration pending |
| Incorrect test attribution | Medium | Correlate DROP events; disclose lack of known-listener A/B test | Limitation documented |
