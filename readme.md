# 🤖 Gemini AI Chatbot

A simple **AI-powered chatbot** built with **Node.js, Express, and Google Gemini API**.  
This project demonstrates how to integrate **Gemini 2.5 Flash** model into a web-based chatbot with a modern UI.

## 🚀 Features

- Chatbot powered by **Google Gemini 2.5 Flash**
- **Modern chat UI** with message bubbles
- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js + Express
- API integration with **@google/generative-ai**
- Environment variable support with **dotenv**

## ⚙️ Installation

1. Clone the repository

```bash
git clone https://github.com/yusufbahtiarr/gemini-chatbot.git
cd gemini-chatbot
```

2. Install dependencies

```bash
npm install
```

3. Create a **.env** file in the root folder and add your Gemini API key:

```
API_KEY=your_api_key_here
```

4. Run the server

```bash
npm run dev
```

5. Open in browser:

```
http://localhost:3000
```

## 🧠 AI Model

This chatbot uses **Google Gemini 2.5 Flash**, optimized for **fast, single-turn or multi-turn responses**.  
It generates **natural, intelligent replies** to user inputs.

## 📌 How It Works

1. User types a message in the frontend.
2. Message is sent to the backend via **`POST /api/chat`**.
3. Backend forwards the conversation to **Gemini API**.
4. Gemini generates a response and sends it back to frontend.
5. Chat UI displays the AI's answer.

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, Vanilla JS
- **Backend:** Node.js, Express
- **AI Integration:** Google Gemini API (`@google/genai`)
- **Other Packages:** dotenv, cors

## 📷 Preview

![Chatbot Screenshot](screenshot.png)

## 📜 License

MIT License © 2025
