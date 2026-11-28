# Lab 02 – Compute, Network Rules and a Real Linux Service

## 1. Virtual Machine Administration

```bash
python3 azlocal.py vm create vm-demo --group rg-icdfa-lab --size B1s
python3 azlocal.py vm start vm-demo
python3 azlocal.py vm list
```

## 2. Network Security Group Configuration

```bash
python3 azlocal.py nsg create nsg-demo --group rg-icdfa-lab
python3 azlocal.py nsg rule nsg-demo --source 192.168.56.0/24 --port 22 --decision allow --priority 100
```

## 3. Network Access Testing

```bash
python3 azlocal.py nsg test nsg-demo --source 192.168.56.20 --port 22
python3 azlocal.py nsg test nsg-demo --source 203.0.113.20 --port 22
```

## 4. Security Risk Detection and Remediation

```bash
python3 azlocal.py nsg rule nsg-demo --source 0.0.0.0/0 --port 22 --decision allow --priority 200
python3 azlocal.py policy
python3 azlocal.py nsg remove nsg-demo --priority 200
python3 azlocal.py policy
```

## 5. Real Linux Health Service

Start the service from the package's scripts directory:

```bash
python3 health_service.py --port 8088
```

Test the service from another terminal:

```bash
curl http://127.0.0.1:8088/health
```

Verify the listening port:

```bash
ss -ltn | grep 8088
```

**Note:** The VM and NSG commands operate on the local training simulator. The Python health service runs as a real local Linux process.
