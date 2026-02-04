# Apache Hive Setup with Podman on Windows
## Complete Installation and Usage Guide

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Testing the Installation](#testing-the-installation)
4. [Using Hive (Running SQL Commands)](#using-hive-running-sql-commands)
5. [Managing the Services](#managing-the-services)
6. [Connection Details](#connection-details)

---

## Prerequisites

### Install Podman on Windows
1. Download Podman from: https://podman.io/getting-started/installation
2. Install Podman Desktop or Podman CLI
3. Verify installation:
   ```powershell
   podman --version
   ```

---

## Initial Setup

### Step 1: Create Podman Network
```powershell
podman network create hive-network
```

### Step 2: Start HiveServer2 Container
This uses the embedded Derby database (no external database required):

```powershell
podman volume create hive-data
podman run -d `
  --name hiveserver2 `
  --restart unless-stopped `
  --network hive-network `
  -p 10000:10000 `
  -p 10001:10001 `
  -p 10002:10002 `
  -v hive-data:/opt/hive/data `
  -e SERVICE_NAME=hiveserver2 `
  -e SERVICE_OPTS="-Dhive.server2.thrift.http.port=10001 -Dhive.server2.thrift.port=10000 -Dhive.server2.transport.mode=all" `
  apache/hive:4.0.0

# 4. Wait for it to start
timeout /t 30
```

**Note:** Use backticks (`) for line continuation in PowerShell.


### Step 3: Verify Container is Running
```powershell
podman ps
```

Expected output:
```
CONTAINER ID  IMAGE                        COMMAND     CREATED        STATUS        PORTS
xxxxxxxxxx    docker.io/apache/hive:4.0.0              X minutes ago  Up X minutes  0.0.0.0:10000-10002->10000-10002/tcp
```

---

## Testing the Installation

### Test Binary Protocol (Port 10000)
```powershell
podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default -e "SHOW DATABASES;"
```

Expected output:
```
+----------------+
| database_name  |
+----------------+
| default        |
+----------------+
```

### Test HTTP Protocol (Port 10001)
```powershell
podman exec -it hiveserver2 /opt/hive/bin/beeline -u "jdbc:hive2://localhost:10001/default;transportMode=http;httpPath=cliservice" -e "SHOW DATABASES;"
```

Expected output:
```
+----------------+
| database_name  |
+----------------+
| default        |
+----------------+
```

---

## Using Hive (Running SQL Commands)

### Interactive Mode (Recommended for Multiple Commands)

#### Using Binary Protocol:
```powershell
podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default
```

#### Using HTTP Protocol:
```powershell
podman exec -it hiveserver2 /opt/hive/bin/beeline -u "jdbc:hive2://localhost:10001/default;transportMode=http;httpPath=cliservice"
```

Once inside, you'll see the Beeline prompt:
```
jdbc:hive2://localhost:10000/>
```

### Example SQL Commands in Interactive Mode:

```sql
-- Show all databases
SHOW DATABASES;

-- Create a new database
CREATE DATABASE test_db;

-- Use the database
USE test_db;

-- Create a table
CREATE TABLE employees (
    id INT,
    name STRING,
    department STRING,
    salary DOUBLE
);

-- Insert data
INSERT INTO employees VALUES (1, 'John Doe', 'Engineering', 75000.0);
INSERT INTO employees VALUES (2, 'Jane Smith', 'Marketing', 65000.0);
INSERT INTO employees VALUES (3, 'Bob Johnson', 'Engineering', 80000.0);

-- Query data
SELECT * FROM employees;

-- Query with WHERE clause
SELECT name, salary FROM employees WHERE department = 'Engineering';

-- Show tables
SHOW TABLES;

-- Describe table structure
DESCRIBE employees;

-- Exit Beeline
!quit
```

### One-off Command Mode (For Single Commands)

If you want to run just one command without entering interactive mode:

```powershell
podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default -e "SHOW DATABASES;"
```

---

## Managing the Services

### Stop HiveServer2
```powershell
podman stop hiveserver2
```

### Start HiveServer2 (After Stopping)
```powershell
podman start hiveserver2

# Wait for it to be ready (20-30 seconds)
timeout /t 30
```

### Restart HiveServer2
```powershell
podman restart hiveserver2
timeout /t 30
```

### Check Container Status
```powershell
# Show running containers
podman ps

# Show all containers (including stopped)
podman ps -a
```

### View Container Logs
```powershell
# View all logs
podman logs hiveserver2

# View last 50 lines
podman logs hiveserver2 --tail 50

# Follow logs in real-time
podman logs hiveserver2 -f
```

---

## Connection Details

### Binary Protocol (Thrift)
- **Port:** 10000
- **JDBC URL:** `jdbc:hive2://localhost:10000/default`
- **Use Case:** Traditional JDBC connections, better performance
- **Connect Command:**
  ```powershell
  podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default
  ```

### HTTP Protocol
- **Port:** 10001
- **JDBC URL:** `jdbc:hive2://localhost:10001/default;transportMode=http;httpPath=cliservice`
- **Use Case:** Firewall-friendly, works through HTTP proxies
- **Connect Command:**
  ```powershell
  podman exec -it hiveserver2 /opt/hive/bin/beeline -u "jdbc:hive2://localhost:10001/default;transportMode=http;httpPath=cliservice"
  ```

### Web UI (Optional)
- **Port:** 10002
- **URL:** http://localhost:10002
- **Use Case:** Monitor HiveServer2 status and queries through browser

---

## Daily Workflow

### Morning - Start Your Work
```powershell
# Start the container (if stopped)
podman start hiveserver2

# Wait for it to be ready
timeout /t 30

# Connect and start working
podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default
```

### Evening - Stop Your Work
```powershell
# Exit Beeline (inside the session)
!quit

# Stop the container to free resources
podman stop hiveserver2
```

### Next Day - Resume Work
```powershell
# Start the container (your data is preserved!)
podman start hiveserver2
timeout /t 30

# Continue where you left off
podman exec -it hiveserver2 /opt/hive/bin/beeline -u jdbc:hive2://localhost:10000/default
```

## JDBC Connection Notes

### Binary Mode (Thrift)
To connect using the JDBC driver in **binary mode**, simply change the server to `localhost`.  
Once this is done, the connection will be established successfully.  
Just double-check that the **port number matches the one configured in Apache Hive** (usually `10000`).

### HTTP Mode
For an **HTTP connection**, first change the server to `localhost` then you only need to add the **proxy server** and **proxy port** while creating the connection.  
After configuring these, the JDBC connection will work over HTTP without any additional changes.

Figure: Wireshark
![Hive Setup Screenshot 1](https://github.com/user-attachments/assets/d8949c4a-d2a5-4f0b-80a6-4645610f30e8)

Figure: Fiddler
![Hive Setup Screenshot 2](https://github.com/user-attachments/assets/303ec64d-a51e-4de1-8a2f-8d2cc6d783ac)



