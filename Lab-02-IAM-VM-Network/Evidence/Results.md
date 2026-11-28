# Lab 02 – Results and Observations

## 1. Virtual Machine Administration

The simulated virtual machine `vm-demo` was successfully created in resource group `rg-icdfa-lab`.

- Size: B1s
- Operating system: Ubuntu (simulated record)
- Initial state: Stopped
- Final state: Running

The VM list confirmed that the virtual machine was present and running.

## 2. Network Security Group

The network security group `nsg-demo` was successfully created.

The default network decision was deny.

An SSH allow rule was configured:
- Source: 192.168.56.0/24
- Port: 22
- Priority: 100
- Decision: Allow

## 3. Network Access Tests

| Source IP | Port | Result |
|---|---:|---|
| 192.168.56.20 | 22 | Allow |
| 203.0.113.20 | 22 | Deny |

The tests confirmed that the restricted SSH rule allowed traffic from the specified network and denied traffic from an address outside that network.

## 4. Security Finding and Remediation

A second SSH rule was added using source `0.0.0.0/0`, which allows SSH from any IPv4 source.

The first policy assessment returned:
- Resources checked: 2
- Findings count: 1
- Control: ssh-exposure
- Finding: SSH allowed from any IPv4 source
- Affected resource: nsg-demo

The risky rule with priority 200 was removed.

The second policy assessment returned:
- Resources checked: 2
- Findings count: 0
- Findings: None

This confirmed that the identified SSH exposure finding was resolved in the simulator.

## 5. Real Linux Health Service

The Python health service was successfully started on port 8088.

The curl command returned a healthy response:

```json
{
  "status": "healthy",
  "system": "CCSE-102 local Linux service"
}
```

The `ss` command confirmed that the service was listening on:

`127.0.0.1:8088`

## 6. Conclusion

The practical demonstrated simulated virtual machine administration, network security rule configuration, access testing, security risk identification and remediation.

It also demonstrated how to start and test a real Linux health service using Python, curl and ss.

The simulated cloud operations were performed in the local training environment and did not modify a production cloud network.
