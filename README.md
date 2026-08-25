# 💬 PDF Q&A ChatBot


## 🔗 Live Application

You can try the live, hosted version of this application here:

**Streamlit Cloud Link:** [https://sanketkshirsagar05-python-pdf-qa-chatbot-app-g3ij2z.streamlit.app/](https://sanketkshirsagar05-python-pdf-qa-chatbot-app-g3ij2z.streamlit.app/)

---

## ✨ Key Features

* **Multi-PDF Support:** Upload and process multiple PDF files simultaneously.
* **Conversational RAG:** The chatbot uses **LangChain** and a **FAISS** vector store with **Gemini Embeddings** for accurate, context-aware answers with chat history memory.
* **Smooth UX:** Implements Streamlit's `on_click` callbacks for responsive button state changes (e.g., instant switch between "App Info" and "Back to Chat").
* **Performance:** Utilizes Streamlit's resource caching (`@st.cache_resource`) to speed up PDF processing and RAG initialization on re-runs.

---

## 📁 Project Structure

The structure of this repository follows standard Streamlit deployment conventions, making it easy to set up and run.

| File/Folder | Purpose | Notes |
| :--- | :--- | :--- |
| **`app.py`** | **Main Application Script** | Contains all the Python code for the Streamlit UI, RAG pipeline functions (PDF loading, chunking, vector storage), and the conversational logic. This is the file you run with `streamlit run app.py`. |
| **`requirements.txt`** | **Dependencies List** | Lists all necessary Python libraries (Streamlit, LangChain, PyPDF2, langchain-google-genai, etc.) required to run the application. |
| **`.streamlit/`** | **Configuration Directory** | Streamlit's configuration folder. This is where secrets and general app settings are stored. |
| **`secrets.toml`** | **API Key Storage** | Located inside the `.streamlit/` folder. This file securely stores the `GEMINI_API_KEY` necessary for the application's AI and embedding services, crucial for deployment on Streamlit Cloud. |


## 🛠️ Setup and Installation

### Prerequisites

1.  **Python 3.9+**
2.  **Gemini API Key:** Obtain your key from [Google AI Studio](https://ai.google.dev/gemini-api/docs/api-key).

### 1. Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Sanketkshirsagar05/Python-Pdf-QA-ChatBot](https://github.com/Sanketkshirsagar05/Python-Pdf-QA-ChatBot)
    cd Python-Pdf-QA-ChatBot
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### 2. API Key Configuration

The application requires your Gemini API key to function.

1.  Ensure you have a folder named **`.streamlit`** in the root directory.
2.  Create a file named **`secrets.toml`** inside the `.streamlit/` folder.
3.  Add your API key to this file exactly as shown:

    ```toml
    # .streamlit/secrets.toml
    GEMINI_API_KEY="YOUR_API_KEY_HERE"
    ```

---

## 🚀 How to Run the App Locally

Execute the Streamlit application from your terminal:

```bash
streamlit run app.py
