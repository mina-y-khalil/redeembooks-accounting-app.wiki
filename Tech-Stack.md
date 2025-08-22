# 🛠️ Tech Stack

This document provides a complete breakdown of the technologies, libraries, and tools used in the **RedeemBooks Accounting App**.  

---

## ⚙️ Backend
- **Flask** — Lightweight Python framework used to build RESTful APIs.  
- **SQLAlchemy** — ORM (Object Relational Mapper) to handle database models, queries, and relationships.  
- **Python** — Core backend programming language used for logic and API development.  
- **Flask-Login** — Authentication system for user sessions and secure login/logout handling.  

---

## 🗄️ Database
- **PostgreSQL** — Relational database used to store users, vendors, categories, invoices, and payments.  
- **Alembic** — Manages schema migrations for database consistency.  

---

## 🎨 Frontend
- **React** — JavaScript library for building the user interface.  
- **Redux** — State management system ensuring normalized data across vendors, categories, invoices, and payments.  
- **Redux Thunks** — Middleware to handle async API calls and dispatch actions.  
- **React Router** — Client-side routing for navigation between pages.  

---

## 🔗 React Hooks
- **useState** — Manage local component state (form inputs, toggles, modals).  
- **useEffect** — Handle side effects such as fetching data on component load.  
- **useDispatch** — Dispatch Redux actions from React components.  
- **useSelector** — Access Redux state inside React components.  
- **useRef** — Manage references to DOM elements (e.g., focus handling in modals).  

---

## 🔑 Authentication
- **Flask-Login** — Session-based user authentication.  
- **CSRF Protection (csrfFetch)** — Ensures secure requests from frontend to backend.  

---

## 🧪 Testing & Documentation
- **Postman** — API testing tool to verify routes, permissions, and error handling.  

---

## 🎨 Design & UI Tools
- **Figma** — Wireframing and prototyping user flows and page layouts.  
- **Photoshop & Illustrator** — Creating and editing UI graphics.  

---

## 🚀 Deployment
- **Render** — Current hosting platform for backend + frontend.  
- **Planned Migration: AWS or Azure** — Future upgrade for scalability and enterprise-grade deployment.  

---
