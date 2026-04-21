🚀 2-Tier Cloud Application on Azure (Spring Boot + PostgreSQL)
📌 Project Overview

This project demonstrates the design and deployment of a 2-Tier cloud application on Microsoft Azure.

The application is an Employee Management System built using Spring Boot and connected to Azure Database for PostgreSQL.

It follows a production-style architecture by separating the application and database layers.

🏗️ Architecture
User (Browser / cURL)
        │
        ▼
Azure VM (Spring Boot API)
        │
        ▼
Azure PostgreSQL Database (employeedb)
⚙️ Tech Stack
☁️ Cloud Platform
Microsoft Azure
💻 Compute
Azure Virtual Machine (Ubuntu 22.04 LTS)
🌐 Networking
Virtual Network (VNet)
Subnet
Network Security Group (NSG)
🔙 Backend
Java 17
Spring Boot
Spring Data JPA
🗄️ Database
Azure Database for PostgreSQL (Flexible Server)
🛠️ Tools
Apache Maven
PostgreSQL Client
cURL
SSH
🚀 Features
Add Employee
View All Employees
Get Employee by ID
Update Employee
Delete Employee
RESTful API Design
Secure PostgreSQL Connection (SSL)
📂 Project Structure
employee-api/
│
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/com/example/employeeapi/
│   │   │   ├── controller/
│   │   │   ├── model/
│   │   │   ├── repository/
│   │   │   └── EmployeeApiApplication.java
│   │   └── resources/
│   │       └── application.properties
🔧 Setup & Installation
1️⃣ Connect to VM
ssh azureuser@<your-vm-ip>
2️⃣ Install Java & Maven
sudo apt update
sudo apt install openjdk-17-jdk maven -y

Verify:

java -version
mvn -version
3️⃣ Install PostgreSQL Client
sudo apt install postgresql-client -y
🗄️ Database Setup
psql -h <your-server>.postgres.database.azure.com -U <username> -d postgres
CREATE DATABASE employeedb;
🔐 Environment Variables
export DB_HOST='your-server.postgres.database.azure.com'
export DB_USER='your-username'
export DB_PASSWORD='your-password'
export DB_NAME='employeedb'
▶️ Build & Run Application
Build
mvn clean package -DskipTests
Run
java -jar target/employee-api-1.0.0.jar

App runs on:

http://<your-vm-ip>:8080
📡 API Endpoints
Method	Endpoint	Description
GET	/api/employees	Get all employees
GET	/api/employees/{id}	Get employee
POST	/api/employees	Add employee
PUT	/api/employees/{id}	Update employee
DELETE	/api/employees/{id}	Delete employee
🧪 Testing with cURL
Add Employee
curl -X POST http://<vm-ip>:8080/api/employees \
-H "Content-Type: application/json" \
-d '{"name":"Gowtham","email":"gowtham@gmail.com","department":"Cloud","salary":40000}'
Get All Employees
curl http://<vm-ip>:8080/api/employees
Update Employee
curl -X PUT http://<vm-ip>:8080/api/employees/1 \
-H "Content-Type: application/json" \
-d '{"name":"Gowtham","email":"gowtham@gmail.com","department":"DevOps","salary":50000}'
Delete Employee
curl -X DELETE http://<vm-ip>:8080/api/employees/1
🔒 Security
NSG rules restrict inbound traffic
SSH key authentication for VM
SSL enabled for PostgreSQL connection
Environment variables for credentials
Azure firewall rules configured
📊 Results
Successfully deployed Spring Boot API on Azure VM
Connected securely to Azure PostgreSQL
Performed full CRUD operations
Verified end-to-end connectivity
📚 Key Learnings
Azure Infrastructure Setup
PostgreSQL Managed Database
Spring Boot Deployment
Secure DB Connectivity (SSL)
REST API Development
🎯 Conclusion

This project demonstrates how to build and deploy a production-style 2-tier cloud application using Azure services.

It provides hands-on experience in:

Cloud infrastructure provisioning
Backend API development
Secure application deployment
