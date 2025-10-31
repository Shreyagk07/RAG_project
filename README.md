# Retrieval-Augmented Generation (RAG) Project

This project is a complete Retrieval-Augmented Generation (RAG) application. It uses a vector database (Qdrant) to store document embeddings and an LLM (via OpenRouter) to generate answers to user queries based on the retrieved context. The interface is built with Streamlit.

## 🚀 Features

* **Document Ingestion:** Automatically loads and processes documents from a local folder.
* **Vector Storage:** Uses Qdrant to efficiently store and retrieve document embeddings.
* **LLM Integration:** Connects to a variety of models through OpenRouter for flexible and powerful text generation.
* **Web Interface:** A simple and interactive chat interface built with Streamlit.

## 🛠️ Tech Stack

* **Python:** Core application language.
* **Streamlit:** For the interactive web UI.
* **Qdrant:** Vector database for embedding storage and retrieval.
* **OpenRouter:** LLM gateway to access various models.
* **uv:** Python package manager (used for setup).
* **Sentence-Transformers:** (or similar) For generating text embeddings.

---

## 🏁 Getting Started

Follow these instructions to set up and run the project on your local machine.

### 1. Prerequisites

* [Python 3.10+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads/)
* [uv](https://github.com/astral-sh/uv) (or `pip`)
    ```bash
    # Example install for uv
    pip install uv
    ```

### 2. Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Shreyagk07/RAG_project.git](https://github.com/Shreyagk07/RAG_project.git)
    cd RAG_project
    ```

2.  **Create a virtual environment and install dependencies:**
    This project uses `uv`. The `pyproject.toml` and `uv.lock` files define the dependencies.
    ```bash
    # Create a virtual environment
    uv venv
    
    # Activate the environment
    # On Windows (Powershell/CMD):
    .venv\Scripts\activate
    # On macOS/Linux (bash):
    source .venv/bin/activate
    
    # Install dependencies from the lock file
    uv pip sync
    ```
    *(If you don't use `uv`, you can fall back to `pip` if you have a `requirements.txt` file: `pip install -r requirements.txt`)*

3.  **Set up your Environment Variables:**
    Your API key must be kept secret. This project reads it from a `.env` file.
    
    * Create a file named `.env` in the root of the project.
    * Add your OpenRouter API key to it:

    ```ini
    OPENROUTER_API_KEY="sk-or-v1-your-secret-api-key-here"
    ```

---

## 🏃‍♀️ How to Run the Application

1.  **Add Your Documents:**
    Place the PDF, TXT, or other documents you want to chat with into the `uploads/` directory.

2.  **Create the Vector Database:**
    (You may need to run this step once to ingest your documents)
    ```bash
    # This command may be different based on your main.py or vector_db.py
    # Check your code for the correct file to run for ingestion.
    python vector_db.py 
    ```
    *Note: Update the command above if your ingestion script is named differently (e.g., `main.py`).*

3.  **Run the Streamlit App:**
    Once your vector store is built, start the web application:
    ```bash
    streamlit run streamlit_app.py
    ```

4.  **Open in Browser:**
    Streamlit will provide a local URL in your terminal (usually `http://localhost:8501`). Open this URL in your web browser to start chatting with your documents.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details (if you add one).
