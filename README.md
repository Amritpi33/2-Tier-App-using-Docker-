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
