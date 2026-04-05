# 🤖 ChatBot Project

A conversational **ChatBot** built with Python that can respond to user queries and hold basic conversations.

---

## 📌 About

This project is a Python-based chatbot that takes user input and responds intelligently using predefined rules or a trained model. It can be extended to handle various topics and conversation flows.

---

## ✨ Features

- 💬 Interactive conversational interface
- 🧠 Intelligent responses to common queries
- 📝 Easy to add new responses and intents
- 🔄 Continuous conversation loop
- 🚀 Lightweight and fast
- 🛠️ Easy to customize and extend

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Python | Core programming language |
| NLTK / re | Natural language processing |
| JSON | Storing intents and responses |

---

## 📁 Project Structure

```
chatBot_project/
│
├── chatbot.py          # Main chatbot script
├── intents.json        # Intents, patterns and responses
├── train.py            # Training script (if ML-based)
├── model.pkl           # Saved trained model
└── requirements.txt    # Dependencies
```

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/Chetna3110/chatBot_project.git
cd chatBot_project
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the chatbot
```bash
python chatbot.py
```

4. Start chatting! Type your message and press Enter.

---

## 💬 Example Conversation

```
You: Hello
Bot: Hi there! How can I help you?

You: What is your name?
Bot: I am a chatbot created by Chetna!

You: Bye
Bot: Goodbye! Have a great day!
```

---

## 🧠 How It Works

```
User Input
    ↓
Text Preprocessing (lowercase, tokenize)
    ↓
Match Intent / Pattern
    ↓
Pick a Response
    ↓
Display to User
```

---

## 👩‍💻 Author

**Chetna Bharti** — [@Chetna3110](https://github.com/Chetna3110)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
