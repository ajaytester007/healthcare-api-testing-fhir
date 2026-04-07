# 🏥 Healthcare API Testing – FHIR Framework

## 🚀 Overview
This repository demonstrates an enterprise-style API testing framework designed for healthcare systems using **FHIR (Fast Healthcare Interoperability Resources)** standards.

It simulates real-world validation scenarios across **payer, provider, and EHR platforms**, focusing on **data integrity, authentication, and regulatory compliance**.

---

## 🧠 Key Capabilities

- 🔹 FHIR Patient resource validation
- 🔹 REST API testing using industry-standard patterns
- 🔹 Authentication & token-based API access
- 🔹 JSON payload validation and schema checks
- 🔹 Negative testing (invalid inputs, auth failures)
- 🔹 Microservices-based API validation approach

---

## 🏗️ Architecture
Client → API Layer → Authentication → FHIR Resources → Validation → Reporting


---

## 🛠️ Tech Stack

- Java  
- REST Assured  
- TestNG  
- JSON Validation  
- Maven  

---

## 📁 Project Structure
api-tests/ → API test cases (FHIR validation)
payloads/ → Sample FHIR JSON payloads
utils/ → Authentication & utility classes
pom.xml → Build configuration


---

## ▶️ How to Run

```bash
mvn clean test
