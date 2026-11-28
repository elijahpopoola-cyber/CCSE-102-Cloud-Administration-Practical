
# Lab 01 – Practical Results

| Activity | Result |
|---|---|
| Simulator initialisation | Already initialised |
| Resource group creation | Successful |
| Resource group tagging | Successful |
| Analyst Reader assignment | Executed |
| Write permission test | Denied |
| VM creation test | Denied |
| Resource lock | Applied successfully |
| Policy assessment | 1 check, 0 findings |
| Resource unlock | Successful |

## Resource Group Details

- Name: rg-icdfa-lab
- Location: local-linux
- Owner: Student
- Environment: training
- Final lock status: false

## RBAC Security Test

The analyst account was assigned the Reader role at the resource group scope.

The simulator returned:

ERROR: RBAC DENIED: analyst lacks permission write on group:rg-icdfa-lab

This confirmed that write operations were restricted.

## Policy Assessment

- Checked: 1
- Findings count: 0
- Simulation: true

## Conclusion

The practical demonstrated the importance of resource governance, least-privilege access and resource protection.
