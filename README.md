# 🏥 Hospital Management System (Python + SQLite)

## 📖 Overview
The **Hospital Management System** is a Python-based application designed to streamline the management of hospital operations.  
It allows administrators and receptionists to efficiently manage **departments, doctors, patients, appointments, prescriptions, and billing** using a command-line interface.

This project uses **SQLite3** as the database for secure, lightweight, and offline data storage.

---

## ⚙️ Features

### 🏢 Department Management
- Add and view hospital departments.

### 👨‍⚕️ Doctor Management
- Add, view, update, and delete doctor records.
- Link doctors to specific departments.

### 👩‍🦰 Patient Management
- Add, view, update, and delete patient details.

### 📅 Appointment Scheduling
- Schedule appointments between doctors and patients.
- View all upcoming appointments.

### 💊 Prescription Handling
- Add and view prescriptions linked to appointments.

### 💰 Billing System
- Generate and view patient bills with date and amount details.

---

## 🧩 Tech Stack

| Component | Technology |
|------------|-------------|
| Programming Language | Python 3 |
| Database | SQLite3 |
| Library | `sqlite3`, `datetime` |
| Interface | Command-Line (CLI) |

---

## 📂 Database Structure

| Table Name | Description |
|-------------|--------------|
| `Departments` | Stores hospital department names |
| `Doctors` | Contains doctor details and department references |
| `Patients` | Holds patient personal information |
| `Appointments` | Links patients and doctors with date/time |
| `Prescriptions` | Stores medicines and dosage per appointment |
| `Billing` | Contains patient billing details |
| `MedicalRecords` | (Optional) Stores diagnosis and treatments |
| `DoctorAvailability` | (Optional) Tracks doctor schedules |

---

## ▶️ How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/hospital-management-system.git
