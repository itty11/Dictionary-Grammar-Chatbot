---
title: Dictionary & Grammar Chatbot
emoji: 📘
colorFrom: indigo
colorTo: blue
sdk: gradio
sdk_version: 5.49.1
app_file: app.py
pinned: false
---

# 📖 Dictionary & Grammar Chatbot

An **AI-powered English assistant** that helps you with:

- ✅ Grammar correction  
- 📘 Word and phrase meanings  
- 💬 Rephrasing and phrase suggestions  
- ✏️ Example sentence generation  

---

## 🧠 Overview

This chatbot uses **Hugging Face Transformers** and **Gradio** to provide a complete linguistic assistant.  
It not only corrects grammatical mistakes but also explains meanings, rephrases phrases, and gives example sentences —  
making it ideal for students, writers, and professionals.

---

## ⚙️ Features

| Feature | Description |
|----------|-------------|
| 🧩 Grammar Correction | Detect and fix grammatical errors using T5-based models |
| 📘 Meaning & Definition | Get detailed meanings and contextual understanding |
| 💬 Phrase Suggestions | Suggest improved reworded alternatives |
| ✏️ Example Sentences | Generate example usages of your phrase or sentence |

---

## 🧾 Models Used

- [`vennify/t5-base-grammar-correction`](https://huggingface.co/vennify/t5-base-grammar-correction) – Grammar correction  
- [`facebook/bart-large-cnn`](https://huggingface.co/facebook/bart-large-cnn) – Meaning, phrase suggestions, and sentence examples  

---

## 🚀 Run Locally

Clone the repository and install dependencies:

git clone https://huggingface.co/spaces/ittyavira/dictionary-grammar-chatbot

cd dictionary-grammar-chatbot

pip install -r requirements.txt

python app.py

## 🧰 Requirements

gradio==5.49.1

transformers>=4.44.0

torch>=2.0.0

## 🧩 Example

<img width="1347" height="598" alt="image" src="https://github.com/user-attachments/assets/a205ddba-3a4b-4596-a90f-712fb93cb4cf" />


<img width="1350" height="592" alt="image" src="https://github.com/user-attachments/assets/88168832-fcce-44a6-a72d-8610756abd0c" />



## 🧑‍💻 Author

Developed by Ittyavira C Abraham

🎓 MCA (AI) @ Amrita Vishwa Vidyapeetham

💡 Passionate about AI, NLP, and Intelligent Chatbots
