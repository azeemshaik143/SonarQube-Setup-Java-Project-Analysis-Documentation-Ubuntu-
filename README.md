# SonarQube-Setup-Java-Project-Analysis-Documentation-Ubuntu-
Here's a **detailed documentation** based on the commands you used to **install SonarQube**, **configure it as a service**, and **analyze a Java-based web application (Java Web Calculator App)** using SonarQube and Maven on an Ubuntu server

## 🧰 Prerequisites

* Ubuntu Server (20.04+ recommended)
* 2 GB+ RAM (4 GB+ recommended)
* Internet access
* Access to SonarQube UI via a browser

---

## 📝 Overview

This guide covers the following:

1. System Update
2. Java and Maven Installation
3. SonarQube Installation and Configuration
4. Analyzing a Java Application using SonarQube
5. Creating and Running SonarQube as a Systemd Service

---

## 🔄 Step 1: System Update

```bash
sudo apt -y update
sudo apt -y upgrade
```
<img width="851" height="120" alt="10" src="https://github.com/user-attachments/assets/7ee2f19a-8bbe-48c9-8c41-313f49249f2f" />

---

## 💻 Step 2: Clone Java Web Calculator App

```bash
git clone https://github.com/mrtechreddy/Java-Web-Calculator-App.git
cd Java-Web-Calculator-App
```
<img width="896" height="181" alt="11" src="https://github.com/user-attachments/assets/61a3fa9f-979f-428a-be48-c43b6fdfd29e" />

---

## ☕ Step 3: Install Java (OpenJDK 17)

SonarQube and the Java application require Java 17:

```bash
sudo apt install openjdk-17-jre-headless -y
```
<img width="827" height="275" alt="12" src="https://github.com/user-attachments/assets/36c2cc9f-659b-4422-a9e8-61a987fc00f3" />


## 📦 Step 4: Install Maven

Maven is needed to build and analyze Java projects.

```bash
sudo apt install maven -y
```
<img width="606" height="157" alt="13" src="https://github.com/user-attachments/assets/6d147b74-361a-4e76-bc4d-55c778492fa2" />


## 📊 Step 5: Install SonarQube

### 🔧 5.1 Create a system user for SonarQube

```bash
sudo adduser --system --no-create-home --group --disabled-login sonarqube
```

### 📥 5.2 Download and Extract SonarQube

```bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.6.0.92116.zip
sudo apt install unzip -y
sudo unzip sonarqube-10.6.0.92116.zip
sudo mv sonarqube-10.6.0.92116 sonarqube
```
<img width="1323" height="598" alt="14" src="https://github.com/user-attachments/assets/25cf0b7e-7bed-43ac-98d4-751910dccae2" />

### 📁 5.3 Set Permissions

```bash
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```
<img width="739" height="139" alt="15" src="https://github.com/user-attachments/assets/35d4714a-4076-4a28-b80c-913c8a281581" />

---

## ▶️ Step 6: Enable and Start SonarQube Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
```

Check status:

```bash
sudo systemctl status sonarqube
```
<img width="1244" height="275" alt="16" src="https://github.com/user-attachments/assets/73a72d47-8dc9-4be2-a0b8-2ab3225f18b1" />


> Access the SonarQube Web UI at: `http://<your-server-ip>:9000`
<img width="1321" height="670" alt="1" src="https://github.com/user-attachments/assets/b9cd1e33-7294-4906-8291-aeacf416025b" />

---

## 🔑 Step 7: Get SonarQube Authentication Token

1. Login to the SonarQube Web UI (`http://<your-server-ip>:9000`)
2. Go to **My Account → Security**
3. Generate a token (e.g., `maven-token`)
4. Copy the token (you’ll use it below)
<img width="1121" height="639" alt="2" src="https://github.com/user-attachments/assets/b19b8c82-98e7-48d8-b902-e7d1accf1bbd" />
<img width="1288" height="592" alt="3" src="https://github.com/user-attachments/assets/5cc4d7a1-16d1-4ab0-a116-2524fe1e919d" />
<img width="1339" height="689" alt="4" src="https://github.com/user-attachments/assets/fc4395df-6935-4f9e-86af-ae7775622949" />
<img width="1293" height="594" alt="5" src="https://github.com/user-attachments/assets/84b66cf4-7d49-4fea-8baa-c94776d977ba" />

---

## 🧪 Step 8: Analyze the Java Project

From within the cloned directory:

```bash
cd ~/Java-Web-Calculator-App
```

Run analysis using Maven:

```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=webapp-add \
  -Dsonar.host.url=http://<your-server-ip>:9000 \
  -Dsonar.login=squ_16caff3e9eeabdbad5217a2cc2e141bf197c6130
```
<img width="821" height="70" alt="6" src="https://github.com/user-attachments/assets/9a6351b3-b660-4d54-bbe7-b9d9daedd1f3" />

Replace:

* `<your-server-ip>` with your actual IP address (e.g., `16.16.90.46`)
* `sonar.login` value with your generated token
* `sonar.projectKey` with a unique key for your project

---

## 📈 Step 9: View Results in SonarQube

Once the scan is complete, open the SonarQube UI:

```
http://<your-server-ip>:9000
```

Navigate to **Projects**, and you should see your project listed with analysis results.
<img width="1319" height="683" alt="8" src="https://github.com/user-attachments/assets/2f21dcd3-db6c-499e-a6cc-07b50da8292c" />
<img width="1318" height="614" alt="9" src="https://github.com/user-attachments/assets/a7cd4068-608c-4492-9e99-a29bc255fc91" />


