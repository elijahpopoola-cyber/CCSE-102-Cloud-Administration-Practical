
# CCSE-102 – Lab 01: Resource Governance, RBAC and Policy

## 1. Laboratory Environment
- Operating System: Kali Linux
- Tool: ICDFA Azure-style Simulator
- Programming Language: Python 3
- Script: azlocal.py

## 2. Objectives
- Create and manage resource groups.
- Configure resource tags.
- Assign and test RBAC permissions.
- Test unauthorised virtual machine creation.
- Apply and remove resource locks.
- Perform policy assessment.

## 3. Commands Executed

### Simulator Initialisation
```bash
python3 azlocal.py init
```
Result: Already initialised. The existing laboratory configuration was retained.

### Resource Group Creation
```bash
python3 azlocal.py group create rg-icdfa-lab --owner Student --environment training
python3 azlocal.py group list
```

Result: Resource group created successfully.

### RBAC Configuration
```bash
python3 azlocal.py access assign analyst Reader group:rg-icdfa-lab
python3 azlocal.py access check analyst write group:rg-icdfa-lab
```

Result: Write permission denied as expected.

### Virtual Machine Creation Test
```bash
python3 azlocal.py --actor analyst vm create denied-demo --group rg-icdfa-lab
```

Result: RBAC DENIED. The analyst could not create a virtual machine.

### Resource Lock
```bash
python3 azlocal.py group lock rg-icdfa-lab
```

Result: Resource group locked successfully.

### Policy Assessment
```bash
python3 azlocal.py policy
```

Result:
- Checks performed: 1
- Findings: 0
- Simulation: true

### Resource Unlock
```bash
python3 azlocal.py group unlock rg-icdfa-lab
python3 azlocal.py group list
```

Result: Resource group successfully unlocked.

## 4. Security Findings

1. Reader permissions prevented unauthorised write operations.
2. Virtual machine creation was denied for the analyst account.
3. Resource tags improved resource identification and governance.
4. Resource locking provided an additional protection mechanism.
5. Policy assessment returned zero findings for the check performed.

## 5. Conclusion

The laboratory demonstrated successful resource group administration, resource tagging, role-based access control, resource locking and policy assessment using the ICDFA local simulator.

The access-denial tests confirmed the importance of least-privilege access management in cloud infrastructure.
