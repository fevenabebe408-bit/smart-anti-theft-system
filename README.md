# Smart Anti-Theft System

## Group 4 Project

## 1. Project Overview

The Smart Anti-Theft System is a web-based software project developed by Group 4. The system aims to support security monitoring and improve the management of theft-related security concerns through a digital platform.

The application uses React.js for frontend development and FastAPI for backend development. These technologies provide communication between the user interface and backend services.

The project focuses on applying modern web development technologies to create a system that supports security-related operations.

## 2. Project Objectives

### General Objective

To develop a web-based Smart Anti-Theft System that supports security monitoring and theft-related information management.

### Specific Objectives

- Develop a user-friendly web interface.
- Implement backend services using FastAPI.
- Integrate React.js with FastAPI.
- Process application requests through backend APIs.
- Organize and manage security-related information.
- Improve communication between frontend and backend components.
- Build a foundation for future system improvements.

## 3. Technologies Used

### Frontend: React.js

React.js is used to develop the user interface.

Main responsibilities:
- Create reusable UI components.
- Display application information.
- Handle user interactions.
- Manage frontend application state.
- Communicate with backend APIs.

### Backend: FastAPI

FastAPI is used to develop backend services.

Main responsibilities:
- Handle HTTP requests.
- Process application data.
- Provide API endpoints.
- Manage backend application logic.
- Send responses to frontend requests.

### Programming Languages
- JavaScript
- Python

## 4. System Architecture

The system follows a frontend and backend architecture.

```text
             USER
               |
               v
       REACT.JS FRONTEND
               |
               | HTTP Requests
               v
        FASTAPI BACKEND
               |
               v
       APPLICATION LOGIC
               |
               v
          API RESPONSE
               |
               v
       REACT.JS FRONTEND
               |
               v
       DISPLAY RESULTS
```

## 5. Main System Components

### Frontend Component
The frontend provides the user interface and allows users to interact with the application.

### Backend Component
The backend handles application requests and processes data using FastAPI.

### API Integration
The API connects the React.js frontend with the FastAPI backend and enables communication between the two components.

### Application Logic
The backend processes requests according to the functionality implemented in the system.

## 6. System Requirements

### Functional Requirements

The system is intended to support its implemented security-related functions through the web application.

- Provide a user interface.
- Communicate with backend services.
- Process application requests.
- Display backend responses.
- Organize security-related information.

### Non-Functional Requirements

**Usability:** The application should provide an understandable user interface.

**Performance:** The application should process requests efficiently.

**Maintainability:** The system should support future updates and improvements.

**Reliability:** The application should handle requests consistently.

**Security:** Security-related information should be handled appropriately.

## 7. Project Structure

The project contains frontend and backend components.

```text
Smart-Anti-Theft-System/
│
├── frontend/
│   └── React.js Application
│
├── backend/
│   └── FastAPI Application
│
└── README.md
```

Note: This is an illustrative structure. Update the folder names to match the actual repository.

## 8. Installation and Setup

### Prerequisites

- Python
- Node.js
- npm
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/fevenabebe408-bit/smart-anti-theft-system.git
```

Navigate to the project directory:

```bash
cd smart-anti-theft-system
```

### Step 2: Backend Setup

Navigate to the actual backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

Windows:

```bash
venv\Scripts\activate
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

Start FastAPI:

```bash
uvicorn main:app --reload
```

### Step 3: Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Note: Adjust commands and directory names according to the actual project configuration.

## 9. API Documentation

FastAPI provides interactive API documentation when the application is running.

Swagger UI:

```text
http://127.0.0.1:8000/docs
```

Alternative API documentation:

```text
http://127.0.0.1:8000/redoc
```

## 10. Benefits of the Project

- Provides experience in modern web application development.
- Demonstrates frontend and backend integration.
- Applies React.js and FastAPI technologies.
- Supports security-related software development.
- Improves teamwork and collaborative development skills.
- Provides a foundation for future system enhancements.

## 11. Future Improvements

Possible future improvements include:

- Additional security monitoring capabilities.
- Improved notification functionality.
- Enhanced reporting and analytics.
- Improved user experience.
- Additional backend services.
- Better system integration.

## 12. Project Contributors

**Group 4 – Smart Anti-Theft System**

1. Feven Abebe
2. Petrosi Tsibeka
3. Selemon Tilahun
4. Zehara Assen

---

**Project:** Smart Anti-Theft System

**Group:** Group 4

**Frontend:** React.js

**Backend:** FastAPI
