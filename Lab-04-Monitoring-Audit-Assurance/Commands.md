# LAB 04: Monitoring, Alerts, Audit Trail and Assurance Reporting

## 1. Aim

To configure monitoring alerts, generate monitoring samples, inspect audit logs, assess security policies and generate a cloud operations assurance report using the CCSE-102 local Linux simulator.

## 2. Commands Performed

```bash
python3 azlocal.py monitor rule high-cpu --threshold 85

python3 azlocal.py monitor sample

python3 azlocal.py monitor alerts

python3 azlocal.py monitor logs --limit 25

python3 azlocal.py policy

python3 azlocal.py report --output evidence/cloud_operations_report.json

sha256sum evidence/cloud_operations_report.json
```

## 3. Description of Activities

1. Created a CPU monitoring alert rule with an 85% threshold.
2. Generated synthetic monitoring samples.
3. Inspected monitoring alerts to identify CPU readings above the threshold.
4. Examined the latest 25 audit log entries.
5. Executed a cloud security policy assessment.
6. Generated a JSON cloud operations report.
7. Calculated the SHA-256 checksum of the generated report.

## 4. Evidence Collected

- Monitoring alert output.
- CPU utilisation readings.
- Audit trail entries.
- Security policy assessment.
- Cloud operations JSON report.
- SHA-256 checksum.

## 5. Conclusion

The practical demonstrated monitoring configuration, alert generation, audit log inspection, security policy assessment and assurance report generation.
