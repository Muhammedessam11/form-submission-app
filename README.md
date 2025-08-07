# Form Submission App (Node.js + Express)

This is a simple web application where users can submit a form via an HTML page. The backend is built with Node.js and Express and displays the submitted data in the response. The entire app is containerized using Docker.

## 🧾 Features

- HTML page with a basic form
- Express.js server to handle form submission
- Displays the submitted data
- Dockerized setup using `node:18` base image

---

## 📂 Project Structure

form-submission-app/
├── Dockerfile
├── package.json
├── server.js
└── public/
    └── index.html

## 🛠️ Prerequisites

- Docker installed
- (If not using Docker) Node.js and npm installed

---

## 🚀 How to Run the App (Docker)

1. **Build the Docker image:**

```bash
docker build -t image-name .
```

2. **RUN Container :**

```bash
docker run -d -p 3000:3000 image-name
```

## Example Request

```
GET http://<your-public-ip>:3000
```

## Note

If you are running this on an AWS EC2 instance, make sure to open **port 3000** in your EC2 instance's **Security Group** settings to allow external traffic.