# LAB 04: MONITORING, ALERTS, AUDIT TRAIL AND ASSURANCE REPORTING

## Aim
To configure monitoring alerts, inspect audit logs, assess security policies and generate a cloud operations assurance report.

## Commands Performed

```bash
python3 azlocal.py monitor rule high-cpu --threshold 85

python3 azlocal.py monitor sample

python3 azlocal.py monitor alerts

python3 azlocal.py monitor logs --limit 25

python3 azlocal.py policy

python3 azlocal.py report --output evidence/cloud_operations_report.json

sha256sum evidence/cloud_operations_report.json
```

## Description
1. Configured a CPU monitoring alert with an 85% threshold.
2. Generated monitoring samples.
3. Inspected CPU monitoring alerts.
4. Examined the latest 25 audit log entries.
5. Performed a security policy assessment.
6. Generated a cloud operations JSON report.
7. Calculated the SHA-256 checksum of the report.

## Evidence
- Monitoring alert output.
- CPU utilisation readings.
- Audit trail.
- Security policy assessment.
- JSON assurance report.
- SHA-256 checksum.

## Conclusion
The practical demonstrated monitoring, alert configuration, audit log inspection, policy assessment and cloud operations reporting.
