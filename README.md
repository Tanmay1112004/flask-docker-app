# Flask Docker Application 🐍

A simple Python Flask web application containerized using Docker. This project demonstrates how to build, run, and manage a Flask application using Docker containers.

## 🚀 Project Overview

This project contains a basic Flask web application with an HTML template. It includes a health-check endpoint and uses Gunicorn as the production WSGI server inside Docker.

## 🛠️ Technologies Used

- Python 3.12
- Flask
- HTML & CSS
- Docker
- Gunicorn

## 📁 Project Structure

```text
flask-docker-app/
│
├── templates/
│   └── index.html
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .gitignore
└── README.md
```

## 💻 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/Tanmay1112004/flask-docker-app.git
```

### 2. Navigate to the project

```bash
cd flask-docker-app
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
venv\Scripts\activate
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 6. Run the application

```bash
python app.py
```

Open your browser:

```text
http://localhost:5000
```

## 🐳 Run Using Docker

### 1. Build Docker Image

```bash
docker build -t flask-demo .
```

### 2. Run Docker Container

```bash
docker run -d -p 5000:5000 --name flask-container flask-demo
```

### 3. Check Running Containers

```bash
docker ps
```

### 4. View Container Logs

```bash
docker logs flask-container
```

### 5. Stop Container

```bash
docker stop flask-container
```

### 6. Remove Container

```bash
docker rm flask-container
```

## 🔍 Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Flask application home page |
| `/health` | Application health check |

Health-check URL:

```text
http://localhost:5000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

## 📦 Docker Configuration

The Dockerfile uses:

- `python:3.12-slim` as the base image.
- `/app` as the working directory.
- `requirements.txt` to install dependencies.
- Port `5000` for the Flask application.
- Gunicorn to run the application inside the container.

## 🎯 Learning Objectives

Through this project, I practiced:

- Creating a Flask application using Python.
- Working with HTML templates.
- Managing Python dependencies.
- Creating a Dockerfile.
- Building Docker images.
- Running and managing Docker containers.
- Understanding port mapping.
- Checking application health.

## 👨‍💻 Author

**Tanmay Kshirsagar**

- GitHub: [Tanmay1112004](https://github.com/Tanmay1112004)
- LinkedIn: [Tanmay Kshirsagar](https://linkedin.com/in/tanmay-kshirsagar)

---

⭐ If you find this project useful, feel free to explore the repository and give it a star!
