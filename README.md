# 🚀 FastAPI + Streamlit Social Media App

A full-stack web application built with **FastAPI (backend)** and **Streamlit (frontend)** that allows users to authenticate, upload media, and view a personalized feed.

---

## 📌 Features

* 🔐 User Authentication (JWT-based)
* 📤 Upload Images & Videos (via ImageKit)
* 📰 Personalized Feed (user-specific posts)
* ❌ Delete Posts (owner-only access)
* ⚡ Async FastAPI backend
* 🎯 Simple and interactive Streamlit UI

---

## 🛠️ Tech Stack

### Backend

* FastAPI
* SQLAlchemy (Async)
* FastAPI Users (Authentication)
* PostgreSQL / SQLite (dev)
* ImageKit (Media storage)

### Frontend

* Streamlit

---

## 📂 Project Structure

```
1stapp/
│
├── app/                # Backend logic (models, schemas, users)
├── main.py             # FastAPI entry point
├── frontend.py         # Streamlit frontend
├── .env                # Environment variables (not committed)
├── .gitignore
└── README.md
```

---



## ▶️ Run the Application

### Start Backend (FastAPI)

```bash
uvicorn main:app --reload
```

👉 API Docs: http://127.0.0.1:8000/docs

---

### Start Frontend (Streamlit)

```bash
streamlit run frontend.py
```

---

## 🌐 API Endpoints (Key)

* `POST /auth/register` → Register user
* `POST /auth/jwt/login` → Login
* `POST /upload` → Upload media
* `GET /feed` → Get user feed
* `DELETE /posts/{id}` → Delete post

---

## 🚀 Deployment (Planned / Next Steps)

This project is ready for deployment. Future improvements include:

* 🔹 Deploy FastAPI on **Render / Railway**
* 🔹 Deploy Streamlit on **Streamlit Cloud**
* 🔹 Switch from SQLite → PostgreSQL (production)
* 🔹 Add Docker support
* 🔹 Improve UI/UX
* 🔹 Add pagination & likes/comments system
* 🔹 Secure API (CORS restrictions, validation)

---

## 🧠 Learning Highlights

* Built async APIs with FastAPI
* Implemented authentication using FastAPI Users
* Integrated third-party storage (ImageKit)
* Connected frontend with backend APIs
* Structured a full-stack Python project

---

## 📌 Author

**Saurav Kumar**

---


