# 🤖 Telegram Bot Automation – n8n Workflow

This project is a **basic Telegram bot automation built using n8n**.  
It listens to user messages on Telegram and responds to specific commands like `/start` and `/help`.

This workflow is useful for:
- Learning Telegram bot automation
- Creating lead bots
- Building customer support or info bots
- n8n practice projects

---

## 🔧 Workflow Overview

The workflow follows these steps:

1. **Telegram Trigger**
   - Listens to incoming Telegram messages.
   - Triggered when a user sends a message to the bot.

2. **IF Condition**
   - Checks the text message sent by the user.
   - If message is `/start` or `/help` → Send welcome message
   - Else → Send default reply

3. **Telegram Send Message**
   - Sends response back to the same chat ID.

---

## 📂 Files Included

- `Lead-Automation.json`  
  → n8n exported Telegram bot workflow

---

## ⚙️ How to Use This Workflow

### 1️⃣ Create Telegram Bot
- Open **@BotFather** on Telegram
- Create a new bot
- Copy the **Bot Token**

### 2️⃣ Import Workflow in n8n
- Open n8n
- Click **Import**
- Upload `Lead-Automation.json`

### 3️⃣ Configure Telegram Credentials
- Open **Telegram Trigger** node
- Add Telegram API credentials
- Paste your **Bot Token**

### 4️⃣ Activate Workflow
- Save and activate the workflow
- Send `/start` to your bot on Telegram

---

## 💬 Bot Responses

### `/start` or `/help`

