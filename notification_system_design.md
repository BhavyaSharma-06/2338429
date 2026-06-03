# Notification System Design

## Overview
This project is a Notification System that handles different types of notifications such as Event updates, Placement alerts, and Result announcements. The system fetches notifications from a backend API and displays them in a structured format.

---

## Objective
The main objective of this system is to provide real-time and structured notification delivery for students or users in an efficient and organized way.

It ensures:
- Easy access to updates
- Categorization of notifications
- Clear timestamp tracking

---

## Features
- Fetch notifications from API
- Display notifications based on type:
  - Event
  - Placement
  - Result
- Show message and timestamp
- Environment-based configuration using `.env`
- Error handling for invalid or failed API requests

---

## Tech Stack
- Node.js
- JavaScript (ES6)
- Axios (for API calls)
- dotenv (for environment variables)

---

## System Flow
1. Application starts (`index.js`)
2. Environment variables are loaded from `.env`
3. API request is sent using authentication token
4. Response is received from server
5. Notifications are parsed and displayed in console/UI

---

## Notification Structure
Each notification contains:

- ID: Unique identifier  
- Type: Category (Event / Placement / Result)  
- Message: Notification content  
- Timestamp: Time of event  

Example:{
"ID": "12345",
"Type": "Event",
"Message": "tech-fest",
"Timestamp": "2026-06-03 10:00:00"
}


---

## Error Handling
- Invalid token → Unauthorized error
- Missing `.env` → process.env undefined error
- API failure → handled using try/catch blocks

---

## Future Improvements
- UI dashboard for notifications
- Real-time WebSocket updates
- Filtering and search by type
- Database integration for persistence

---

## Author
Bhavya Sharma  
Roll No: 2338429
