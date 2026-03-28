# 📋 Student Registration App — AWS EC2 + RDS

<div align="center">

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![RDS](https://img.shields.io/badge/RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)

*Full-stack Student Registration CRUD app — Spring Boot REST API + React frontend, hosted on AWS EC2 with managed RDS (MariaDB)*

</div>

---

## 📌 Overview

A full-stack **Student Registration CRUD Application** deployed end-to-end on AWS. The **Spring Boot** backend connects to an **AWS RDS (MariaDB)** managed database over a private VPC connection, while the **React** frontend is served from the same **EC2** instance — demonstrating real-world cloud app hosting with proper networking and security group configuration.

---

## 🏗️ AWS Architecture

```
           Internet
               │
               ▼
  ┌────────────────────────┐
  │     Security Group     │
  │  Port 22  — SSH        │
  │  Port 80  — Frontend   │
  │  Port 8080— Backend    │
  └──────────┬─────────────┘
             │
  ┌──────────▼─────────────┐
  │     EC2 Instance        │
  │     Amazon Linux 2      │
  │                         │
  │  ┌─────────────────┐   │
  │  │  React Frontend  │   │  ← Port 80
  │  │  (served static) │   │
  │  └─────────────────┘   │
  │  ┌─────────────────┐   │
  │  │  Spring Boot API │   │  ← Port 8080
  │  └────────┬────────┘   │
  └───────────┼─────────────┘
              │ Port 3306 (private)
  ┌───────────▼─────────────┐
  │  AWS RDS (MariaDB)       │
  │  db.t3.micro             │
  │  Database: student_db    │
  │  Not publicly accessible │
  └─────────────────────────┘
```

---

## 📁 Repository Structure

```
crud-app-aws-ec2-rds/
├── backend/                        # Spring Boot REST API
│   ├── src/
│   │   └── main/
│   │       ├── java/               # Controllers, Services, Models, Repositories
│   │       └── resources/
│   │           └── application.properties   # DB connection config
│   └── pom.xml
├── frontend/                       # React application
│   ├── src/
│   │   ├── components/
│   │   └── App.jsx
│   └── package.json
└── README.md
```

---

## ⚡ Application Features

| Operation | HTTP Method | Endpoint |
|---|---|---|
| Register a student | `POST` | `/api/students` |
| Get all students | `GET` | `/api/students` |
| Get student by ID | `GET` | `/api/students/{id}` |
| Update student | `PUT` | `/api/students/{id}` |
| Delete student | `DELETE` | `/api/students/{id}` |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Axios |
| Backend | Java 17 · Spring Boot · Spring Data JPA |
| Database | MariaDB on AWS RDS |
| Compute | AWS EC2 (Amazon Linux 2) |
| Networking | AWS VPC · Security Groups · Private Subnet for RDS |

---

## 🚀 Deployment Guide

### Step 1 — Launch EC2 Instance

1. **EC2 → Launch Instance**
   - AMI: `Amazon Linux 2`
   - Instance type: `t3.micro`
2. **Security Group** — add inbound rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Your IP only |
| HTTP | 80 | 0.0.0.0/0 |
| Custom TCP | 8080 | 0.0.0.0/0 |

3. Attach a key pair → **Launch**

---

### Step 2 — Create RDS Instance

1. **RDS → Create Database**
   - Engine: `MariaDB`
   - Template: `Free tier`
   - DB instance: `db.t3.micro`
   - DB name: `student_db`
2. **Security Group** — allow inbound port `3306` from the **EC2 security group only** (not `0.0.0.0/0`)
3. Note the **RDS Endpoint** for the next step

---

### Step 3 — Set Up the Database

```bash
# SSH into your EC2 instance
ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>

# Install MariaDB client
sudo apt update && sudo apt install mariadb-client -y

# Connect to RDS
mysql -h <RDS-ENDPOINT> -u admin -p

# Run these SQL commands
CREATE DATABASE student_db;
CREATE USER 'appuser'@'%' IDENTIFIED BY '<your_secure_password>';
GRANT ALL PRIVILEGES ON student_db.* TO 'appuser'@'%';
FLUSH PRIVILEGES;
EXIT;
```

---

### Step 4 — Deploy Spring Boot Backend

```bash
# Install Java 17 and Maven
sudo apt install openjdk-17-jdk maven -y

# Clone the repo
git clone https://github.com/Sanket006/crud-app-aws-ec2-rds.git
cd crud-app-aws-ec2-rds/backend
```

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mariadb://<RDS-ENDPOINT>:3306/student_db
spring.datasource.username=appuser
spring.datasource.password=<your_secure_password>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=8080
```

```bash
# Build and start the backend
mvn clean package -DskipTests
java -jar target/*.jar &
```

Backend running at: `http://<EC2-PUBLIC-IP>:8080`

---

### Step 5 — Deploy React Frontend

> Open a **new terminal tab** for this step.

```bash
ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>

# Install Node.js
curl -fsSL https://rpm.nodesource.com/setup_18.x | sudo bash -
sudo yum install -y nodejs

cd crud-app-aws-ec2-rds/frontend

# Point frontend to your backend
echo "REACT_APP_API_URL=http://<EC2-PUBLIC-IP>:8080" > .env

# Build and serve
npm install
npm run build

# Install and configure Apache to serve the React build
sudo yum install -y httpd
sudo cp -r build/* /var/www/html/
sudo systemctl start httpd
sudo systemctl enable httpd
```

Frontend running at: `http://<EC2-PUBLIC-IP>:80`

---

### Step 6 — Verify

```bash
# Check backend health
curl http://localhost:8080/api/students

# Check Apache is serving frontend
curl http://localhost:80

# Check all services
sudo systemctl status httpd
```

---

## ⚙️ Environment Variables

| Variable | Description | Example |
|---|---|---|
| `spring.datasource.url` | RDS JDBC connection string | `jdbc:mariadb://<rds-endpoint>:3306/student_db` |
| `spring.datasource.username` | DB username | `appuser` |
| `spring.datasource.password` | DB password | use a secrets manager in prod |
| `REACT_APP_API_URL` | Backend API base URL | `http://<ec2-ip>:8080` |

> ⚠️ Never commit real credentials to Git. Use environment variables or AWS Secrets Manager in production.

---

## 📌 Key Learnings

- Deployed a full-stack Java + React app on AWS from scratch
- Configured EC2 security groups for least-privilege network access
- Connected Spring Boot to AWS RDS over a private VPC connection — RDS not exposed to public internet
- Understood the difference between public and private subnet access patterns

---

## 🔗 Related Projects

| Repo | Description |
|---|---|
| [student-app-kubernetes](https://github.com/Sanket006/student-app-kubernetes) | Same app scaled up on Kubernetes |
| [student-app-docker-compose](https://github.com/Sanket006/student-app-docker-compose) | Same app running locally with Docker Compose |
| [terraform-aws-iac](https://github.com/Sanket006/terraform-aws-iac) | Automate this EC2 + RDS setup with Terraform |

---

## 👨‍💻 Author

**Sanket Ajay Chopade** — DevOps Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanketchopade07)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Sanket006)
