# Todo List API using FastAPI & SQLite 🚀

A simple backend Todo List application built using FastAPI and SQLite.  
This project demonstrates RESTful API development with persistent storage, CRUD operations, and API testing using Swagger UI and Postman.

---

## 📌 Project Overview

This project is a backend REST API that allows users to create, view, update, and delete todo items. The API is built using FastAPI and uses SQLite as a database to store data persistently. It is designed as a learning project to understand backend development concepts and real-world API workflows.

---

## 🛠️ Technologies Used

- **Python**
- **FastAPI** – backend web framework
- **SQLite** – lightweight database
- **SQLAlchemy** – ORM for database interaction
- **Pydantic** – data validation
- **Uvicorn** – ASGI server
- **Postman / Swagger UI** – API testing

---

## ⚙️ Features

- Create a new todo
- Retrieve all todos
- Update an existing todo
- Delete a todo
- Automatic ID generation
- Persistent data storage using SQLite
- Interactive API documentation with Swagger UI

---

## 📂 Project Structure

```
Todo List using FastAPI/
│── main.py
│── todos.db
│── README.md
```

---

## ▶️ How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy
```

---

### 2️⃣ Start the Server

```bash
python -m uvicorn main:app --reload
```

---

### 3️⃣ Access the API

- Home:
```
http://127.0.0.1:8000/
```

- Swagger UI (API Documentation):
```
http://127.0.0.1:8000/docs
```

---

## 🧪 API Endpoints

| Method | Endpoint | Description |
|------|--------|------------|
| GET | `/` | Health check |
| POST | `/todos` | Create a new todo |
| GET | `/todos` | Get all todos |
| PUT | `/todos/{id}` | Update a todo |
| DELETE | `/todos/{id}` | Delete a todo |

---

## 🧪 Example Request (POST /todos)

```json
{
  "title": "Learn FastAPI",
  "completed": false
}
```

---

## 📌 Testing

- APIs can be tested using:
  - **Swagger UI** (`/docs`)
  - **Postman**

The project follows standard REST API practices used in real-world backend development.

---

## 🚨 Limitations

- No authentication (JWT not implemented)
- Designed for learning and small-scale usage
- Not production-deployed

---

## 📚 Learning Outcomes

- FastAPI fundamentals
- RESTful API design
- SQLite database integration
- SQLAlchemy ORM usage
- CRUD operations
- API testing with Swagger UI and Postman
- Backend project structuring

---

## 👤 Author

Created as part of a backend development learning project using FastAPI.
