# Change record CHG-LAB-001
**Scope:** Personal Windows workstation; temporary outbound port block and logging change.
**Objective:** Validate endpoint filtering while preserving HTTPS connectivity.
**Pre-change:** Export baseline policy; record existing logging settings.
**Implementation:** Create LAB-SEC-001; enable Public profile logging; test and inspect logs.
**Acceptance criteria:** Matching outbound DROP evidence; successful TCP 443 test; temporary rule removed.
**Rollback:** Remove only LAB-SEC-001 and verify absence. Restore original logging values through firewall properties. Avoid broad policy import unless necessary and reviewed.
**Status:** Rule removal verified; logging restoration pending confirmation. Baseline export retained privately.
**Governance:** Illustrative change record; no external approver or production change board involved.
