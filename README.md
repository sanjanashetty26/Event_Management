# 🎉 Event Management System

## 📌 Project Overview

Event Management System is a full-stack web application designed to simplify the process of creating, managing, and participating in events. It allows users to register, log in, browse available events, and manage event details through a user-friendly interface.

The system provides secure authentication, dynamic event management, and database integration using MongoDB.

---

## 🚀 Features

### 🔐 User Authentication
- User registration and login system
- Secure user authentication
- Session-based access control
- Separate pages for login and signup

### 📅 Event Management
- Create new events
- View all available events
- Update event information
- Delete events
- Store event details in MongoDB

### 🎨 User Interface
- Responsive and clean design
- Interactive web pages using JavaScript
- Custom CSS styling
- Simple and easy-to-use navigation

---

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose ODM

---

## 📁 Project Structure

```
Event-Management-System
│
├── models
│   └── Event.js           # Event database schema
│
├── public
│   ├── index.html         # Home page
│   ├── login.html         # User login page
│   ├── signup.html        # User registration page
│   ├── auth.js            # Authentication logic
│   ├── script.js          # Event management functions
│   ├── auth.css           # Authentication styles
│   └── style.css          # Main application styles
│
├── server.js              # Express server configuration
├── package.json           # Project dependencies
└── package-lock.json
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Event-Management-System.git
```

### 2. Navigate to project directory

```bash
cd Event-Management-System
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start MongoDB

Make sure MongoDB is running locally:

```
mongodb://127.0.0.1:27017/eventDB
```

### 5. Run the server

```bash
node server.js
```

The application will run at:

```
http://localhost:3000
```

---



## 🔮 Future Enhancements

- Email notifications for registered users
- Online ticket booking and payments
- Event reminders and calendar integration
- Admin dashboard and analytics
- Image upload for events
- Event search and filtering

---

## 👩‍💻 Developer

Developed by **Sanjana Shetty**

---
