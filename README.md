# 📸 Gallery Service

## 📌 Project Overview
The Gallery Service handles photo uploads and retrieval for travel destinations in the TripDiary application. It stores image metadata in a MySQL database and can store the actual image files locally or in Google Cloud Storage.

---

## 🎯 Mandatory Information
- **Student Name**: Dulanji Amanda Sathsarani
- **Student Number**: 241722009
- **GCP Project ID**: my-diary-project-507309
- **Slack Handle**: Amanda Sathsarani

---

## 🛠 Technology Stack
- Java 25
- Spring Boot 3.4.x
- Spring Data JPA
- MySQL Database
- Google Cloud Storage Integration
- Maven
- Google Cloud Platform (GCP)
- PM2 (Process Manager)

---

## 🚀 Setup / Getting Started Instructions

### Prerequisites
- JDK 25 installed
- Maven installed
- MySQL Server running
- GCP credentials configured (if using GCS)
- Eureka Server and Config Server must be running

### Installation & Execution
1. Clone the repository and navigate to the directory:
   ```bash
   cd gallery-service
   ```
2. Build the project:
   ```bash
   mvn clean install
   ```
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```
The service will start on port `8083`.
