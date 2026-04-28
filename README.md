# Exist-quiz-bot.
A“An interactive Telegram quiz bot with scoring and leaderboard system”
# 🧠 Exist Quiz Bot

An interactive Telegram quiz bot designed for nursing students preparing for the Ethiopian licensing exam.

## 🚀 Features
- 📚 MCQ-based quiz system
- 🧮 Real-time scoring
- 📊 Leaderboard system (coming soon)
- 🏥 Focus on communicable diseases
- 🤖 Telegram bot integration

## 🛠️ Tech Stack
- Node.js
- node-telegram-bot-api
- dotenv

## ⚙️ Setup

```bash
git clone https://github.com/adecsbestman-sudo/Exist-quiz-bot.git
cd Exist-quiz-bot
npm install
require('dotenv').config();
const TelegramBot = require('node-telegram-bot-api');

const bot Exist-quiz-bot = new TelegramBot(8715557739:AAHCLBOLzE4_zIBAsPOCrfcnAuiTaa2G1Rc process.env.BOT_TOKEN, { polling: true });

// /start
bot.onText(/\/start/, (msg) => {
  bot.sendMessage(msg.chat.id, "👋 Welcome to Exist Quiz Bot!\nUse /quiz to begin.");
});

// /quiz /quiz 
bot.onText(/\/quiz/, (msg) => {
  bot.sendMessage(msg.chat.id, "🧠 What is 5 + 5?", {
    reply_markup: {
      inline_keyboard: [
        [{ text: "8", callback_data: "wrong" }],
        [{ text: "10", callback_data: "correct" }]
      ]
    }
  });
});

// answers
bot.on("callback_query", (query) => {
  if (query.data === "correct") {
    bot.sendMessage(query.message.chat.id, "✅ Correct!");
  } else {
    bot.sendMessage(query.message.chat.id, "❌ Wrong!");
  }
});
