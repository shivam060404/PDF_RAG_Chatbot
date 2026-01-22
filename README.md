# 🤖 Interactive PDF Chatbot (RAG)

Welcome to the **Interactive PDF Chatbot**! This project lets you "talk" to your PDF documents. Instead of scrolling through dozens of pages to find an answer, you can simply upload your file and ask the bot questions like a normal conversation.

It uses a technique called **RAG (Retrieval-Augmented Generation)** to find exactly the right paragraph in your document and use it to generate a smart, accurate answer.

---

## ✨ Features

**📄 Upload Any PDF:** Works with research papers, reports, manuals, or contracts.
**🧠 Smart Search:** It doesn't just guess; it scans your document to find the exact evidence for its answers.
**💬 Conversational Memory:** The bot remembers what you just said, so you can ask follow-up questions (e.g., "Tell me more about that").
**🚀 Fast & Efficient:** Powered by **Groq** for lightning-fast AI responses and **Pinecone** for instant data retrieval.

---

## 🛠️ Tech Stack

This project is built using powerful, modern AI tools:
**Language:** Python 🐍
**Orchestration:** [LangChain](https://www.langchain.com/) (Connects everything together)
**LLM (The Brain):** Groq API (running `gpt-oss-20b`)
**Vector Database (The Memory):** [Pinecone](https://www.pinecone.io/) (Stores document chunks)
**PDF Tools:** PyMuPDF (Reads the PDF file)

---

## 🚀 How to Run It

The easiest way to run this code is in **Google Colab**.

### 1. Prerequisites
You will need free API keys for the services used.
**Groq API Key:** Get it from [Groq Console](https://console.groq.com/).
**Pinecone API Key:** Get it from [Pinecone Console](https://app.pinecone.io/).

### 2. Setup in Colab
1.  Open the `RAG_Chatbot.ipynb` file in Google Colab.
2.  On the left sidebar, click the **Key/Secrets** icon (🔑).
3.  Add two new secrets:
    * `GROQ_API_KEY` -> Paste your Groq key.
    * `PINECONE_API_KEY` -> Paste your Pinecone key.
4.  Toggle "Notebook access" **ON** for both keys.

### 3. Running the Bot
1.  **Run all the cells** from top to bottom.
2.  **Upload your PDF:** When you reach the "Upload a PDF" cell, a button will appear. Click it to select your file.
3.  **Wait for processing:** The code will read your PDF, chop it into small pieces, and save it to the database.
4.  **Start Chatting:** Scroll to the bottom. You will see a `You:` prompt. Type your question and hit Enter!

---

## 🧠 How It Works (In Simple Terms)

1.  **Reading:** The bot reads your PDF and extracts all the text.
2.  **Chunking:** It breaks that long text into smaller, bite-sized "chunks" (paragraphs).
3.  **Indexing:** It converts those chunks into number lists (vectors) and saves them in Pinecone so it can search them later.
4.  **Retrieving:** When you ask a question, the bot searches Pinecone for the 4 most relevant chunks related to your topic.
5.  **Answering:** It sends your question + the relevant chunks to the AI, which writes a clear answer using *only* the information found in your document.

---

## 📝 Example Interaction

**User:** "What is the main conclusion of this report?"
**Bot:** "The main conclusion is that sales increased by 20% due to the new marketing strategy..."
*(Top retrieved chunk_ids: [12, 4])*

**User:** "Why did that happen?"
**Bot:** "This happened because the team focused on social media ads..."

---

## ⚠️ Note
* Type `exit` or `quit` in the chat prompt to stop the program.
* Ensure your PDF text is readable (scanned images without OCR might not work well).

Enjoy chatting with your documents! 🚀