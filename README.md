# 2-Tier-App-using-Docker-
Intermediate Virtualization – 2-Tier App using Docker   Node.js application connected to MariaDB, containerized with Docker. Includes Dockerfile, docker-compose, app.js, and screenshots demonstrating setup and testing.  
# Intermediate Virtualization – 2-Tier App using Docker

## 📌 Overview
This project demonstrates a **2-tier application** deployed with Docker:  
- **Frontend / App Tier**: Node.js application (Express.js)  
- **Database Tier**: MariaDB container  
- **Network**: Custom Docker bridge network (`sait-network`) for container communication  

The goal was to learn containerization, service separation, and networking in Docker.

---

## ⚙️ Environment & Tools
- Windows host with VMware Workstation 17.x  
- Ubuntu 24.04 VM  
- Docker Engine + VS Code with Docker extension  
- Node.js runtime (inside container)  
- MariaDB container  

---

## 🏗️ Implementation Steps

### Step 1: Create Node.js Application
Created a simple Node.js app (`app.js`) with MySQL driver to connect to MariaDB.  
```js
const express = require('express');
const mysql = require('mysql');
const app = express();
const port = 3000;

const db = mysql.createConnection({
    host: 'mariadb',      // MariaDB container hostname
    user: 'student-name', // First name
    password: 'student-Lastname', // Last name
    database: 'nodeappdb',
});

db.connect((err) => {
    if (err) {
        console.error('Database connection failed:', err.stack);
        return;
    }
    console.log('Connected to MariaDB.');
});

app.get('/', (req, res) => {
    db.query('SELECT NOW() AS currentTime', (err, results) => {
        if (err) {
            res.status(500).send('Error fetching data');
        } else {
            res.send(`<h1>Connected to MariaDB! Current Time: ${results[0].currentTime}</h1>`);
        }
    });
});

app.listen(port, () => {
    console.log(`App running at http://localhost:${port}`);
});

## 🏗️ Implementation Steps

### Step 1: Create Node.js Application
- Wrote `app.js` to connect Node.js → MariaDB.  
- Installed dependencies (`express`, `mysql`).  

📸 Screenshot:  
![Step 1](implementation%20step-1.png)

---

### Step 2: Create Dockerfile
- Built a custom Dockerfile for the Node.js app.  
- Configured working directory, dependencies, and exposed port `3000`.  

📸 Screenshot:  
![Step 2](implementation%20step-2.png)

---

### Step 3: Run MariaDB + Create Docker Network
- Created network: `docker network create sait-network`  
- Started MariaDB container with env variables for db, user, and password.  

📸 Screenshot:  
![Step 3](implementation%20step-3.png)  
![MariaDB and NodeApp](mariadb%20and%20nodeapp.png)

---

### Step 4: Build & Run Node.js App
- Built image: `docker build -t nodeapp .`  
- Ran container: `docker run -d --name nodeapp --network sait-network -p 3000:3000 nodeapp`  

📸 Screenshot:  
![Step 4](implementation%20step-4.png)

---

### Step 5: Verify Application
Opened browser on Ubuntu VM → `http://localhost:3000`  

📸 Screenshot:  
![NodeApp Running](nodeapp%20running%20in%20browser.png)

---

## 📚 Lessons Learned
- Built a **multi-container app** with Docker networking.  
- Practiced writing a Dockerfile and running Node.js in a container.  
- Learned to connect Node.js ↔ MariaDB using a shared Docker network.  
- Validated connectivity by accessing the app in a browser.  

---

## 📝 Marking Criteria
- Show container & image status → ✔️  
- Explain Dockerfile → ✔️  
- Show in VS Code → ✔️  
- Access Node.js app via HTTP → ✔️  

**Total: 100/100**

---

## 🔗 References
- [Docker Documentation](https://docs.docker.com/)  
- [MariaDB Docs](https://mariadb.com/kb/en/documentation/)  
- [Node.js MySQL](https://www.npmjs.com/package/mysql)
