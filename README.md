
# 📄 PDF Q&A Chatbot

An AI-powered PDF Question Answering Chatbot that allows users to upload PDF documents and ask questions based on their content. The application uses Google's Gemini API and Retrieval-Augmented Generation (RAG) to retrieve relevant information and generate answers.

## 🚀 Live Demo

🔗 **Try the application:** https://pdf-app-chatbot-64sbjjaqpdj7oj4n9bb6p7.streamlit.app/

## ✨ Features

- 📤 Upload PDF documents through the Streamlit interface.
- 💬 Ask questions based on the uploaded PDF content.
- 🤖 Generate AI-powered responses using Google Gemini.
- 🔍 Retrieve relevant document information using vector search.
- 🧩 Split PDF content into smaller chunks for efficient retrieval.
- ⚡ Simple and interactive user interface.
- 🔐 Secure API key configuration using environment variables and Streamlit Secrets.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Web application interface |
| LangChain | LLM application framework |
| Google Gemini API | AI-powered question answering |
| ChromaDB | Vector database |
| PyPDF | PDF text extraction |
| Python Dotenv | Environment variable management |

## 🏗️ Project Workflow

1. User uploads a PDF document.
2. The application extracts text from the PDF.
3. Extracted text is divided into smaller chunks.
4. Text chunks are converted into embeddings.
5. Embeddings are stored in ChromaDB.
6. User enters a question.
7. Relevant document chunks are retrieved.
8. Google Gemini generates an answer using the retrieved context.
9. The answer is displayed in the Streamlit interface.

## 📁 Project Structure

```text
PDF-QA-Chatbot/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
└── .env                 # Local API key (not uploaded)
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Riya-Kumari04/PDF-QA-Chatbot.git
```

### 2. Navigate to the project folder

```bash
cd PDF-QA-Chatbot
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure your Google Gemini API key

Create a `.env` file in the project root directory:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Replace the placeholder with your own API key.

**Important:** Never upload your `.env` file or expose your API key publicly.

### 7. Run the application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

## 🔑 API Configuration for Deployment

For Streamlit Community Cloud:

1. Open your app settings.
2. Navigate to **Secrets**.
3. Add your Gemini API key:

```toml
GOOGLE_API_KEY = "your_google_gemini_api_key"
```

4. Save the secrets and restart the application.

## 🌐 Deployment

This application is deployed using **Streamlit Community Cloud**.

🔗 **Live Application:** https://pdf-app-chatbot-64sbjjaqpdj7oj4n9bb6p7.streamlit.app/

## 👩‍💻 Author

**Riya Kumari**

- GitHub: [Riya-Kumari04](https://github.com/Riya-Kumari04)
- Project Repository: [PDF-QA-Chatbot](https://github.com/Riya-Kumari04/PDF-QA-Chatbot)

---

⭐ If you find this project useful, consider giving the repository a star!
