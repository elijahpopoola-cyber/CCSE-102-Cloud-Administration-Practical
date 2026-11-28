# Lab 03 – Storage Access, File Integrity and Backup/Recovery

## 1. Create Storage Account

```bash
python3 azlocal.py storage create sticdfalab --group rg-icdfa-lab
```

## 2. Apply Insecure Storage Configuration

```bash
python3 azlocal.py storage set sticdfalab --public-access true --https-only false
```

## 3. Initial Policy Assessment

```bash
python3 azlocal.py policy
```

## 4. Secure Storage Configuration

```bash
python3 azlocal.py storage set sticdfalab --public-access false --https-only true
```

## 5. Final Policy Assessment

```bash
python3 azlocal.py policy
```

## 6. Upload and Verify Blob

```bash
python3 azlocal.py blob upload sticdfalab operations-file --file samples/operations_data.txt

python3 azlocal.py blob verify sticdfalab operations-file
```

## 7. Backup and Recovery

```bash
python3 azlocal.py backup create known-good

python3 azlocal.py vm stop vm-demo

python3 azlocal.py backup restore known-good --confirm

python3 azlocal.py vm list
```

**Note:** Backup and restore operate on the simulator's JSON inventory, not real cloud data, VM disks or local blob bytes.
