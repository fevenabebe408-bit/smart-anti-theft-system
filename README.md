# Smart Anti-Theft System

### Group 4 Project

A web-based Smart Anti-Theft System developed using React.js and FastAPI. The project focuses on providing a digital platform for monitoring, managing, and responding to theft-related security concerns.

---

## 1. Project Overview

The Smart Anti-Theft System is a software development project designed to support security monitoring and improve the management of theft-related incidents.

The system aims to provide a centralized platform where users can interact with security-related information through a web interface. It uses React.js for frontend development and FastAPI for backend services.

The main goal of this project is to explore how modern web technologies can be used to support security management, improve information handling, and provide a user-friendly system.

## 2. Project Objectives

### General Objective

To develop a web-based Smart Anti-Theft System that supports security monitoring and theft-related information management.

### Specific Objectives

- Develop a user-friendly web interface.
- Build backend services for handling application requests.
- Integrate the frontend with backend APIs.
- Organize and manage security-related information.
- Improve communication between the frontend and backend.
- Provide a foundation for future security system improvements.

## 3. Main Technologies

### Frontend – React.js

React.js is used to develop the user interface.

Its responsibilities include:
- Building reusable UI components.
- Displaying application information.
- Handling user interactions.
- Communicating with backend APIs.
- Managing frontend application state.

### Backend – FastAPI

FastAPI is used to develop backend services and API endpoints.

Its responsibilities include:
- Handling HTTP requests.
- Processing application data.
- Providing API endpoints.
- Connecting frontend requests with backend logic.
- Returning responses to the frontend.

## 4. System Architecture

The application follows a frontend-backend architecture.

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

## 5. Key Project Components

- **User Interface:** Provides the visual interaction layer.
- **Frontend Components:** Organize the React application.
- **API Integration:** Connects React.js with FastAPI.
- **Backend Services:** Process incoming application requests.
- **Application Logic:** Handles the operations supported by the system.

## 6. Technologies and Tools

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| FastAPI | Backend development |
| Python | Backend programming |
| JavaScript | Frontend programming |
| HTML | Web page structure |
| CSS | User interface styling |
| Git | Version control |
| GitHub | Source code hosting |
| Visual Studio Code | Development environment |

## 7. Project Structure

```text
Smart-Anti-Theft-System/
│
├── frontend/
│   └── React application
│
├── backend/
│   └── FastAPI application
│
└── README.md
```

Note: The folder structure above is illustrative. Adjust it to match the actual repository.

## 8. Installation and Setup

### Prerequisites

- Python
- Node.js and npm
- Git
- Visual Studio Code

### Clone the Repository

```bash
git clone https://github.com/fevenabebe408-bit/smart-anti-theft-system.git
```

Navigate into the project:

```bash
cd smart-anti-theft-system
```

### Frontend Setup

Navigate to the actual React frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm start
```

### Backend Setup

Open another terminal and navigate to the FastAPI backend directory:

```bash
cd backend
```

Create and activate a Python virtual environment, then install the dependencies listed in the project's requirements file.

Start the FastAPI application using the actual entry-point module:

```bash
uvicorn main:app --reload
```

The exact folder names, dependency files, and startup commands should be adjusted according to the repository.

## 9. Learning Outcomes

Through this group project, the team gained experience in:

- React.js frontend development.
- FastAPI backend development.
- Python programming.
- JavaScript programming.
- Frontend and backend integration.
- REST API communication.
- Collaborative software development.
- Git and GitHub version control.

## 10. Future Improvements

Possible future improvements include:

- Improving system monitoring capabilities.
- Adding more advanced reporting features.
- Improving user experience.
- Expanding backend functionality.
- Adding appropriate data management and notification capabilities.

## 11. Project Contributors

**Group 4**

1. Feven Abebe
2. Petrosi Tsibeka
3. Selemon Tilahun
4. Zehara Assen

## 12. Developer Information

**Feven Abebe**

Software Engineering Student  
Mekdela Amba University

---

**Project Name:** Smart Anti-Theft System

**Group:** Group 4

**Frontend:** React.js

**Backend:** FastAPI
