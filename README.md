# 📬 Overdue Reply — Finally Send That Email

<div align="center">

**That email you've been ignoring for weeks? Let's fix it in seconds.**

[![Live App](https://img.shields.io/badge/Live%20App-AWS%20Amplify-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://main.d3nbvljcjsam0i.amplifyapp.com)
[![Built with Groq](https://img.shields.io/badge/AI-Groq%20%7C%20Llama%203.3-F55036?style=for-the-badge)](https://console.groq.com)
[![AWS Weekend Challenge](https://img.shields.io/badge/AWS-Weekend%20Challenge%202026-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://builder.aws.com)

</div>

---
## 🖼️ Screenshots

![App Home Screen](src/Screenshot%20(54).png)
![App In Action](src/Screenshot%20(55).png)
![Generated Reply](src/Screenshot%20(56).png)


## 🤔 The Problem

We've all been there. An email sits in your inbox for days... then weeks... then a month. The longer you wait, the harder it feels to reply. You don't know how to address the delay without being awkward or over-apologetic.

**Overdue Reply solves this instantly.**

---

## ✨ What It Does

Paste the email → configure your context → get a ready-to-send reply in seconds.

| Step | What You Do |
|------|-------------|
| 📋 | Paste the email you've been avoiding |
| ⏰ | Select how long you've ignored it (days → over a year) |
| 👤 | Choose your relationship to the sender |
| 🎭 | Pick your tone — Professional, Casual, Apologetic, Direct, or Lighthearted |
| ✉️ | Get a natural, human-sounding reply — copy and send |

---

## 🖼️ Screenshots

> Add your screenshots here

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| 🎨 Frontend | Vanilla HTML, CSS, JavaScript — zero dependencies |
| 🤖 AI | Groq API — Llama 3.3 70B model |
| ☁️ Hosting | AWS Amplify |
| 🔐 Auth | User-supplied Groq API key (never stored) |

---

## ☁️ AWS Services Used

### AWS Amplify
- Hosts the static site
- Continuous deployment connected to this GitHub repo
- Every push to `main` auto-deploys — zero manual steps
- Free tier — no cost for this project

---

## 🏗️ Architecture

```
User Browser
     │
     ▼
AWS Amplify (serves index.html)
     │
     ▼
User pastes Groq API key + email
     │
     ▼
Browser → Groq API (Llama 3.3 70B)
     │
     ▼
AI-generated reply renders instantly
     │
     ▼
User copies reply → sends email ✅
```

> 100% serverless. No backend. No database. Nothing to maintain.

---

## 🚀 Run Locally

No setup required. Just open the file:

```bash
git clone https://github.com/Hackcode18/overdue-reply
cd overdue-reply
open index.html
```

You'll need a free Groq API key from [console.groq.com](https://console.groq.com).

---

## 📦 Deploy Your Own on AWS Amplify

1. Fork this repo
2. Go to [AWS Amplify Console](https://console.aws.amazon.com/amplify)
3. Click **New App → Host web app**
4. Connect your GitHub repo → select `main` branch
5. No build settings needed — Amplify detects it as a static site
6. Click **Save and deploy** ✅

---

## 📁 Project Structure

```
overdue-reply/
├── index.html      # Entire app lives here
├── amplify.yml     # Amplify build config
└── README.md
```

---

## 🏆 Built For

**AWS Weekend Challenge — July 2026**
Turn One Annoying Task Into an App

📝 [Read the full article on AWS Builder Center](https://builder.aws.com/content/3HFh9IqjfTEwiPZ6ONQCMjYCqU7/weekend-annoying-task-challenge-overdue-reply-finally-send-that-email)

---

<div align="center">
Made with 💜 by <strong>Shikaram Ruthika</strong>
</div>
