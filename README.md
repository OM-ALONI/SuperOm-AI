# 🤖 SuperOm-AI

### Your Personal AI Assistant Powered by OpenAI, Telegram & n8n

SuperOm-AI is an AI-powered personal assistant built using **n8n, OpenAI and Telegram Bot API**. It allows users to interact with an AI assistant directly through Telegram and receive intelligent responses in real time.

The project combines AI-powered conversations, automated messaging and conversational memory to create a simple yet powerful personal assistant.

---

## 🚀 Features

- 🤖 **AI-Powered Conversations:** Ask questions and receive intelligent responses using OpenAI.
- 🧠 **Conversational Memory:** Maintains conversation context using n8n Simple Memory.
- 💬 **Telegram Integration:** Chat with your AI assistant directly through Telegram.
- ⚡ **Workflow Automation:** Automates message processing and responses using n8n.
- 🔐 **Credential Security:** API credentials are configured separately inside n8n.
- 💡 **Smart Responses:** Provides clear, friendly and context-aware answers.

---

## 🏗️ Workflow Architecture

The current workflow follows this architecture:

Telegram User  
↓  
Telegram Trigger  
↓  
AI Agent  
↓  
OpenAI Chat Model + Simple Memory  
↓  
Send Telegram Response

### Workflow Components

| Component | Technology | Purpose |
|---|---|---|
| Message Trigger | Telegram | Receives user messages |
| AI Processing | n8n AI Agent | Processes user queries |
| Language Model | OpenAI GPT-5-mini | Generates AI responses |
| Memory | Simple Memory | Maintains conversation context |
| Response | Telegram Bot API | Sends answers to users |

---

## 🛠️ Tech Stack

- n8n – Workflow Automation
- OpenAI API – Artificial Intelligence
- Telegram Bot API – Messaging Integration
- AI Agent – Intelligent Query Processing
- Simple Memory – Conversation Context
- JSON – Workflow Configuration

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/OM-ALONI/SuperOm-AI.git
```

### Step 2: Open n8n

Visit:

https://n8n.io/

Create an n8n account or open your existing instance.

### Step 3: Import Workflow

1. Open your n8n dashboard.
2. Create a new workflow.
3. Open the workflow options menu.
4. Select Import from File.
5. Select `SuperOm-AI-Workflow.json`.

### Step 4: Configure Credentials

Configure your own credentials:

- Telegram Bot Token (create a bot using BotFather).
- OpenAI API credentials.

**Important:** Never share your API keys or Telegram bot token publicly.

### Step 5: Activate Workflow

1. Connect your Telegram credentials.
2. Configure your OpenAI credentials.
3. Verify the workflow connections.
4. Activate or publish your workflow.
5. Open your Telegram bot and send a message.

Your AI assistant is ready! 🚀

## 📸 Project Preview

### Workflow Architecture
![SuperOm AI Workflow](workflow-preview.png)

### Telegram Bot Demo
![SuperOm AI Telegram Demo](telegram-demo.png)

## 🔮 Future Improvements

Planned features:

- [ ] Custom AI personality modes.
- [ ] Advanced long-term memory.
- [ ] Voice message support.
- [ ] PDF and document analysis.
- [ ] Image understanding.
- [ ] Web search integration.
- [ ] AI-powered study assistant.
- [ ] Personalized user profiles.
- [ ] Multiple AI model support.

---

## 🔐 Security

- Never upload API keys or bot tokens.
- Configure credentials securely inside n8n.
- Use environment variables or secure credential storage.
- Do not commit private configuration files.

---

## 👨‍💻 Developer

**OM ANIL BADGUJAR**

B.Tech Computer Science & Engineering Student  
AI | Automation | Python | Full-Stack Development

GitHub: https://github.com/OM-ALONI

---

## ⭐ Support

If you find this project useful, consider giving this repository a ⭐ Star!

Contributions, suggestions and feedback are welcome.

---

**Built with ❤️ by OM | SuperOm-AI**
