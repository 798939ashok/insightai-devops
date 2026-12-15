# InsightAI - Full Stack DevOps Project

InsightAI is a Full Stack AI-powered Data Analytics application, built with React, Python, MariaDB and deployed using a complete CI/CD Pipeline with Jenkins & Docker.

Live App: http://localhost:3004

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React + Vite + Nginx |
| Backend | Python |
| Database | MariaDB |
| AI | Google Gemini API |
| DevOps | Jenkins, Docker, GitHub |

---

## Architecture

GitHub Repo (insightai-devops)
        |
        v
Jenkins Pipeline
  Build -> Scan -> Cleanup -> Deploy
        |
        v
Docker Network: insightainetwork
    - insightaidb (MariaDB) - 3307:3306
    - insightaibackend (Python) - 8000:8000
    - insightai-frontend (React + Nginx) - 3004:80

---

## Project Structure

insightai-devops/
├── insightai-frontend/   # React Frontend
│   └── Dockerfile
├── insightai-backend/    # Python Backend
│   └── Dockerfile
├── Jenkinsfile           # CI/CD Pipeline
└── README.md

---

## CI/CD Pipeline - Jenkins

1. Build: Docker Build for Frontend & Backend
2. Scan: Code & Image Scan
3. Cleanup: Remove Old Containers & Create Network
4. DB Container: MariaDB with Database insightai
5. Backend Container: Python Backend with DB & Gemini Config
6. Frontend Container: React App via Nginx

---

## How to Run

### Using Jenkins (Recommended)

1. Create Jenkins Pipeline Job with this Repo
2. Add Credential in Jenkins:
      - ID: gemini-api-key
      - Type: Secret Text
      - Value: Your Gemini API Key
3. Click Build Now
4. Open http://localhost:3004

### Using Docker Manually

docker network create insightainetwork

docker run -d --name insightaidb --network insightainetwork -p 3307:3306 -e MARIADB_ROOT_PASSWORD=root123 -e MARIADB_DATABASE=insightai -e MARIADB_USER=insightai -e MARIADB_PASSWORD=insightai123 mariadb:latest

docker run -d --network insightainetwork -p 8000:8000 --name insightaibackend -e MYSQL_HOST=insightaidb -e MYSQL_PORT=3306 -e MYSQL_DATABASE=insightai -e MYSQL_USER=insightai -e MYSQL_PASSWORD=insightai123 -e GEMINI_API_KEY=YOUR_KEY -e FRONTEND_ORIGIN=http://localhost:3004 insightaibackend:latest

docker run -d --name insightai-frontend --network insightainetwork -p 3004:80 insightai-frontend:latest

---

## Ports

| Service | URL |
| :--- | :--- |
| Frontend | http://localhost:3004 |
| Backend API | http://localhost:8000 |
| MariaDB | localhost:3307 |

---

## Environment Variables (Backend)

| Variable | Value |
| :--- | :--- |
| MYSQL_HOST | insightaidb |
| MYSQL_PORT | 3306 |
| MYSQL_DATABASE | insightai |
| MYSQL_USER | insightai |
| MYSQL_PASSWORD | insightai123 |
| GEMINI_API_KEY | Stored in Jenkins Credentials |
| FRONTEND_ORIGIN | http://localhost:3004 |

Note: Secrets are never stored in code. They are managed via Jenkins Credentials.

---

## Features

- User Registration & Login
- Data Analytics Dashboard
- AI Insights using Gemini API
- Automated CI/CD with Jenkins
- Containerized Deployment with Docker

---

## Author

Ashok Maddula 
GitHub: https://github.com/798939ashok
