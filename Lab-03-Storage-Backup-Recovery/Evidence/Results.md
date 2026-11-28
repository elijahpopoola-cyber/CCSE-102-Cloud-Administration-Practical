# Lab 03 – Results and Observations

## 1. Storage Account Creation

A simulated storage account named `sticdfalab` was created in resource group `rg-icdfa-lab`.

## 2. Storage Security Assessment

An insecure configuration was deliberately applied:
- Public access: Enabled
- HTTPS-only: Disabled

The initial policy assessment detected insecure storage settings.

## 3. Security Remediation

The storage configuration was corrected:
- Public access: Disabled
- HTTPS-only: Enabled

The subsequent policy assessment confirmed that the reported storage security findings were resolved.

## 4. Blob Upload and File Integrity

The sample file `samples/operations_data.txt` was uploaded to the simulated storage account under the name `operations-file`.

The SHA-256 verification command was executed to check file integrity.

## 5. Backup and Recovery

A simulator inventory backup named `known-good` was created.

The simulated VM `vm-demo` was stopped, and the backup was restored using the confirmation option.

After restoration, the VM inventory showed that `vm-demo` had returned to the `running` state.

## 6. Important Backup Limitation

The backup mechanism snapshots the simulator's JSON inventory only. It does not restore:
- Real Azure storage data.
- Actual virtual machine disks.
- Local blob file bytes.

It demonstrates inventory rollback rather than a complete cloud disaster recovery process.

## 7. Conclusion

The practical demonstrated storage security configuration, policy assessment, security remediation, SHA-256 file integrity verification, and simulated inventory backup and recovery.

It showed the importance of restricting public access, enforcing HTTPS, verifying file integrity and understanding backup scope.
