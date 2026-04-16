# 🚀 AWS RDS Setup and EC2 Connectivity

## 📌 Project Overview

This project demonstrates how to create and configure a MySQL database using Amazon RDS and connect it securely with an EC2 instance.

---

## 🧰 AWS Services Used

* Amazon RDS (MySQL)
* Amazon EC2
* Amazon VPC

---

## 🎯 Objective

To set up a managed relational database in AWS and establish connectivity from an EC2 instance using MySQL client.

---

## 🛠️ Steps Performed

### 1. Created RDS Database

* Selected MySQL engine
* Used Free Tier template
* Configured DB instance (db.t3.micro)
* Set username and password

### 2. Configured Connectivity

* Enabled public access (for testing)
* Allowed port 3306 in security group

### 3. Connected EC2 to RDS

Installed MySQL client:

```bash
sudo apt update
sudo apt install mysql-client -y
```

Connected using:

```bash
mysql -h <RDS-ENDPOINT> -u admin -p
```

### 4. Verified Database

```sql
CREATE DATABASE testdb;
SHOW DATABASES;
```

---

## ✅ Output

* Successfully created RDS MySQL instance
* Connected EC2 to RDS
* Executed SQL queries

---

## 💡 Key Learnings

* AWS RDS setup and configuration
* Security groups and networking basics
* EC2 to RDS connectivity
* MySQL command-line usage

---

## 📌 Future Enhancements

* Deploy web app connected to RDS
* Use private subnet for RDS
* Implement Multi-AZ deployment

---

## 👨‍💻 Author

Swaraj Kawade

