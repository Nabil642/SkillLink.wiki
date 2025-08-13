#  Software Design Specification (SDS)

## 1. Introduction

### 1.1 Purpose
This document outlines the detailed design of the SkillSharing platform, based on the SRS. It describes the architecture, data design, component behavior, UI layout, and API definitions to guide implementation and testing.

### 1.2 Scope
SkillLink is a web-based skill-sharing platform connecting learners with skill providers (skill sharers). The system includes features such as skill posting, booking, reviews, messaging, and notifications.

### 1.3 Audience
- Developers (for system implementation)  
- QA/Testers (to build test cases)  
- Project Evaluators (instructors/supervisors)

### 1.4 Technologies Used
- **Frontend**: html,Javascript 
- **Backend**: php 
- **Database**: mysql 
- **Version Control**: Git (GitHub)  
- **Design Tools**: Trello (task tracking)  

---

## 2. System Overview
A full-stack web application built using MVC architecture. The application supports three user roles: **Learners**, **Skill Sharers**, and optionally **Admins**.

---

## 3. System Architecture

### 3.1 Architectural Pattern: MVC
- **Model**: MongoDB schemas for users, skills, bookings, etc.  
- **View**: React components rendering UI  
- **Controller**: Express routes managing business logic and database communication

### 3.2 High-Level System Diagram

Client (React) <--> Backend API (Express) <--> Database (MongoDB)
|
Auth Service (JWT)
|
Notification Service


---

## 4. Component Design

| Component         | Description                                     | Technologies          |
|------------------|-------------------------------------------------|-----------------------|
| Auth Module       | Handles registration, login, and JWT-based auth | Node.js, bcrypt, JWT  |
| Skill Module      | Create, update, delete skill listings            | MongoDB, Express      |
| Search Module     | Search and filter skills                         | React, Express        |
| Booking Module    | Booking requests (accept/decline)                | MongoDB               |
| Chat Module       | Post-booking messaging                           | Socket.io (optional)  |
| Review System     | Learner reviews and ratings                      | MongoDB               |
| Notification Module | In-app or email notifications                  | Nodemailer/Firebase   |

---

## 5. Database Design

### 5.1 Key Collections and Fields (MongoDB)

- **Users**  
  - `userID`, `name`, `email`, `password`, `role`, 'location'

- **Skills**  
  - `skillID`, `title`, `description`, `category`, `price`, `sharerID`, `image`

- **Bookings**  
  - `bookingID`, `learnerID`, `skillID`, `status`, `timestamp`

- **Reviews**  
  - `reviewID`, `learnerID`, `skillID`, `rating`, `comment`, `date`

- **Messages**  
  - `messageID`, `senderID`, `receiverID`, `text`, `timestamp`

### 5.2 ER Diagram

<img width="1439" height="642" alt="ERD_SkillSharing" src="https://github.com/user-attachments/assets/782256ee-362a-4873-b98b-30e2f9835b2a" />

### 5.3 use case Diagram 
![00c23bbd-ba53-48a7-9b1c-f6507f8ccc38](https://github.com/user-attachments/assets/ac84e954-8ca6-4a95-b000-4796eea5f7e2)

<img width="975" height="975" alt="image" src="https://github.com/user-attachments/assets/22bcd093-6899-4fde-949d-26f2625beff4" />

### 5.4 Class Diagram
<img width="372" height="1350" alt="image" src="https://github.com/user-attachments/assets/de725f6f-7071-45cd-b7f7-03d4e5a6fcd2" />

### 5.5 Sequence Diagram
<img width="1069" height="543" alt="image" src="https://github.com/user-attachments/assets/94cb4ac9-e0f5-49d7-8f4a-c551e2fa0aa5" />

### 5.6 Database Schema
<img width="973" height="648" alt="image" src="https://github.com/user-attachments/assets/8fcebe4c-2eb0-4bc8-b3de-e51c9b259d08" />


---

## 6. User Interface Design

| Page              | Description                            |
|------------------|----------------------------------------|
| Home              | Intro, featured skills                 |
| Login/Register    | User authentication                   |
| Dashboard         | Bookings, posted skills, messages      |
| Skill Listing     | Add/Edit/Delete skill                  |
| Search Page       | Filter/search results                 |
| Profile Page      | Public view of user + ratings         |
| Messaging Page    | Chat interface post-booking           |

---

## 7. API Design

| Endpoint                      | Method | Description                 |
|-------------------------------|--------|-----------------------------|
| `/api/auth/register`         | POST   | User signup                 |
| `/api/auth/login`            | POST   | User login                  |
| `/api/skills`                | POST   | Add new skill               |
| `/api/skills`                | GET    | List all skills             |
| `/api/skills/:id`            | PUT    | Update skill info           |
| `/api/skills/:id`            | DELETE | Remove a skill              |
| `/api/bookings`              | POST   | Create a booking            |
| `/api/bookings/:id/respond`  | POST   | Accept/Decline a request    |
| `/api/messages/:userId`      | GET    | Get conversation history    |
| `/api/reviews`               | POST   | Submit a review             |

---

## 8. Security Design

- **Authentication**: JWT tokens (not stored in localStorage)  
- **Password Hashing**: bcrypt  
- **Input Validation**: Express middleware  
- **Role-Based Access**: Sharer vs. Learner  
- **HTTPS Only**: TLS enforced in deployment  
- **Sanitization**: Protect against XSS, injection attacks  

---

## 9. Assumptions & Constraints

### Assumptions:
- Users have internet access and modern browsers  
- APIs used will remain available  
- Email services (e.g. Nodemailer) will work reliably  

### Constraints:
- MVC architecture is mandatory  
- All functional requirements from SRS must be fulfilled  
- Unit testing required for core components  

---

## 10. Tools & Technologies

| Tool          | Purpose             |
|---------------|---------------------|
| Git & GitHub  | Version control     |
| Trello        | Project management  |
| Figma         | UI design           |
| Postman       | API testing         |

---

## 11. Appendices

-  Architecture Diagram (MVC-based)  
-  ER Diagram  
- API Contract  

