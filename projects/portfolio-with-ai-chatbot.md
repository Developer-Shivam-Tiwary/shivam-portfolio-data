# 🤖 Shivam's AI Assistant | Java Spring Boot Chatbot

An AI-powered chatbot backend built with **Java and Spring Boot**. It powers the chat widget on my portfolio website, answers visitors' questions in real time through an AI API, stores conversations and leads in **MySQL**, and sends me an **email alert (SMTP)** whenever a visitor shares their contact details.

🌐 **Used live on my portfolio:** [shivamtiwary.is-a.dev](https://www.shivamtiwary.is-a.dev/)
☁️ **Backend hosted on:** Render

---

## 📌 About the Project

A portfolio normally only *shows* work. I wanted mine to *talk back*. This bot lets recruiters and clients ask about my skills, projects and education instantly, even when I'm offline, and makes sure I never miss a potential opportunity: if a visitor leaves their details, I get notified by email right away.

This project also helped me practice building a real **full-stack, production-style integration**: a static frontend, a REST backend, an external AI API, a database and an email service, all working together.

---

## ✨ Features

- 💬 Real-time AI chat inside the portfolio website
- 🧠 AI-generated answers through an external AI API
- 📧 **Lead alert system:** an automatic email via SMTP when a visitor shares their details
- 🗄️ Chat and lead data stored in **MySQL**
- 🔌 Clean REST API consumed by the website over HTTP
- 🔊 Chat widget with animated avatar and sound toggle
- ☁️ Deployed on Render, always accessible online

---

## 🏗️ Architecture

```
┌─────────────────────────────┐
│  Portfolio Website          │
│  HTML + CSS + JavaScript    │
│  (chat widget)              │
└──────────────┬──────────────┘
               │  HTTP request (fetch / JSON)
               ▼
┌─────────────────────────────┐
│  Spring Boot Backend        │  ← hosted on Render
│  (REST API, Java)           │
└───────┬─────────┬───────────┘
        │         │
        ▼         ▼
 ┌────────────┐  ┌───────────────┐
 │  AI API    │  │  MySQL        │
 │ (response) │  │ (chats/leads) │
 └────────────┘  └───────────────┘
        │
        ▼
 If visitor shares contact details
        │
        ▼
 📧 SMTP email alert to me
```

---

## 🛠️ Technologies Used & Why

| Technology | Why I used it |
| ---------- | ------------- |
| **Java** | My main language. It is strongly typed, reliable and widely used for backend development in industry. |
| **Spring Boot** | To build the REST backend quickly, with auto-configuration, an embedded server and easy integration with databases, HTTP and email. |
| **REST API (HTTP)** | So the portfolio frontend can talk to the backend using simple JSON requests and responses. |
| **AI API integration** | To give the bot real conversational intelligence instead of hard-coded replies. |
| **MySQL** | To store chat history and lead details permanently in a structured relational database. |
| **SMTP (email)** | To send an instant lead-alert email so I never miss a visitor who shares their contact details. |
| **HTML, CSS, JavaScript** | To build the portfolio site and the chat widget that sends messages to the backend and shows replies. |
| **Render** | To host the Spring Boot backend online, so the website can reach it from anywhere. |
| **Blogger + custom domain** | To host the portfolio frontend. |
| **Git & GitHub** | For version control and sharing the source code. |

---

## 🔄 How It Works

1. A visitor types a message in the chat widget on the portfolio.
2. JavaScript sends the message to the Spring Boot backend over HTTP.
3. The backend sends it to the AI API and gets a reply.
4. The reply is returned to the widget and shown to the visitor.
5. The conversation is saved in MySQL.
6. If the visitor shares their details (for example name, email or phone), the backend sends an **SMTP email alert** to me.

---


## ▶️ Run Locally

**Requirements:** Java JDK 17+ (or the version used in the project), Maven, MySQL

```bash
# 1. Clone the repository
git clone https://github.com/Developer-Shivam-Tiwary/shivam-java-bot.git
cd shivam-java-bot

# 2. Create a MySQL database and set the environment variables (see Configuration)

# 3. Run the application
./mvnw spring-boot:run
```

The backend starts on `http://localhost:8080` by default.

---

## 🚀 Deployment

- **Backend:** Spring Boot app hosted on **Render**, with all secrets added as environment variables.
- **Frontend:** the portfolio, which loads the chat widget and calls the Render URL.

> ⏱️ On some free hosting plans the server sleeps when idle, so the first message after a long gap can take a few seconds.

---

## 📚 What I Learned

- Building REST APIs with Spring Boot
- Integrating an external AI API over HTTP
- Connecting Java to MySQL
- Sending emails with SMTP
- Connecting a JavaScript frontend with a Java backend
- Managing secrets with environment variables
- Deploying a backend to the cloud

---

## 👨‍💻 Author

**Shivam Tiwary**
MCA Student | Full Stack Developer | Java & Web Development
Noida Institute of Engineering and Technology (NIET), Greater Noida

- 🌐 Portfolio: [shivamtiwary.is-a.dev](https://www.shivamtiwary.is-a.dev/)
- 💻 GitHub: [Developer-Shivam-Tiwary](https://github.com/Developer-Shivam-Tiwary)
- 💼 LinkedIn: [shivamtiwarymca](https://www.linkedin.com/in/shivamtiwarymca/)
- 📧 Email: [shivamtiwaryniet@gmail.com](mailto:shivamtiwaryniet@gmail.com)

---

⭐ If you like this project, consider giving it a star!

---
# Project: AI Portfolio Assistant with NVIDIA Nemotron & Magpie TTS
- Live Demo: https://shivamtiwary.blogspot.com/
- GitHub Repo: https://github.com/Developer-Shivam-Tiwary/shivam-java-bot
- Tech Stack: Java 17, Spring Boot, TiDB Cloud, NVIDIA Nemotron 3.5, NVIDIA Magpie TTS, Resend Email API, JavaScript
- Highlights: Multi-step AI visitor verification, custom animated avatar states (Idle, Thinking, Talking), live voice synthesis, and automated email alerts.
