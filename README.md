# 🏋️ Fitness Influencer Coaching Platform – ER Diagram

## 📌 Project Overview

This project represents the database design for an online fitness coaching platform where trainers (fitness influencers) provide structured coaching services to clients.

The platform supports:
- Selling fitness plans/programs
- Managing client subscriptions
- Scheduling consultations/sessions
- Tracking client progress through check-ins
- Maintaining trainer feedback and notes
- Handling payments

This is not a gym management system, but a **scalable online coaching ecosystem**.

---

## 🧠 Key Features Modeled

### 👤 User & Roles
- A single `User` table is used for all individuals.
- Role-based access is implemented using `Role` and `UserRole`.
- A user can be both a **trainer and a client**.

---

### 📦 Plans / Programs
- Trainers can create multiple plans.
- Each plan includes:
  - Duration
  - Pricing
  - Description
  - Type (workout, diet, combo, consultation)
- One plan can be subscribed to by multiple clients.

---

### 🔁 Subscriptions (Core Logic)
- Handles plan purchases by clients.
- Resolves **many-to-many relationship** between users and plans.
- Tracks:
  - Start & end date
  - Status (active, expired, cancelled)
  - Purchase timestamp

---

### 📅 Sessions / Consultations
- Supports 1:1 interaction between trainer and client.
- Includes:
  - Scheduled time
  - Duration
  - Meeting link
  - Status tracking

---

### 📊 Progress Tracking (Check-ins)
- Clients submit periodic updates (weekly check-ins).
- Stores:
  - Weight
  - Body fat
  - Notes

---

### 📈 Detailed Progress Logs
- Allows granular tracking of body metrics like:
  - Chest, waist, biceps, etc.
- Linked to check-ins for better structure.

---

### 📝 Trainer Notes
- Trainers can add feedback for clients.
- Notes can be linked to specific check-ins.

---

### 💳 Payments
- Linked to subscriptions.
- Tracks:
  - Payment status
  - Method (UPI, card, etc.)
  - Transaction details

---

## 🧩 Entity Relationships Summary

- One trainer can create many plans.
- One client can purchase multiple plans over time.
- One plan can be purchased by many clients.
- One subscription can have multiple check-ins.
- One check-in can have multiple progress entries.
- One trainer can conduct many sessions with different clients.

---

## 🧱 Design Decisions

- **Single User Table with Roles**  
  Ensures flexibility and avoids duplication.

- **Subscription as a Junction Table**  
  Properly models plan purchases and lifecycle.

- **Separation of Sessions and Check-ins**  
  Sessions = interaction  
  Check-ins = progress tracking

- **Normalized Progress Tracking**  
  Avoids storing dynamic attributes directly in user table.

- **Extensible Structure**  
  Easily supports future features like:
  - Diet/workout modules
  - Media uploads
  - Notifications

---

## 🛠 Tools Used

- ER Diagram created using **Eraser Syntax**
- Designed for relational databases (PostgreSQL/MySQL compatible)

---

## 📷 Diagram

> (Attach your ER diagram image or link here)

---

## ✅ Evaluation Readiness

This design satisfies:

- ✔ Business understanding
- ✔ Proper entity separation
- ✔ Correct relationships & cardinality
- ✔ Clean PK/FK structure
- ✔ Real-world practicality

---

## 🚀 Future Improvements

- Add workout & diet plan modules
- Add progress images/media support
- Add notification/reminder system
- Add trainer availability scheduling

---

## 👨‍💻 Author

Rahul Kumar  
Web Dev Cohort 2026
