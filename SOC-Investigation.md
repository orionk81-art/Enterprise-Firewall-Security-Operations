# SOC investigation — controlled test event
**Classification:** Authorized lab activity; not a real security incident.

At 19:41:26–27 on December 13, 2026, four TCP outbound DROP events matched destination port 54321. Two were IPv6 and two IPv4. Direction SEND and process ID 15208 appeared in the records. Process identity was not independently verified.

Initial log access failed with permission and path errors. Elevated PowerShell returned administrator status True and successfully listed and read the log. No ACL changes were required.

**Disposition:** Expected security control behavior. No incident escalation warranted for this authorized test. In production, correlate process identity, destination reputation and change authorization before closure.
