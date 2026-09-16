# Private Local RAG with Qwen2.5 (Ollama)

A fully private, local Retrieval-Augmented Generation (RAG) application that allows you to ask questions about your personal PDF and DOCX documents. 

This project uses **Ollama** and the **Qwen2.5** model to run everything locally on your machine without relying on external APIs, ensuring complete data privacy. For faster processing and simpler setup, it uses a lightweight keyword-based search instead of vector embeddings.

## Features

- **100% Local & Private:** No data is sent to the cloud. Everything runs on your own hardware.
- **Fast Keyword Search:** Bypasses the need for complex vector databases and embeddings, retrieving relevant document chunks quickly.
- **Supports Common Formats:** Reads both `.pdf` and `.docx` files out of the box.
- **Dual Interfaces:** Comes with both a Command-Line Interface (CLI) and a web-based Graphical User Interface (GUI) powered by Streamlit.

## Prerequisites

1. **Ollama:** You must have [Ollama](https://ollama.com/) installed and running on your machine.
2. **Qwen2.5 Model:** Pull the required model via Ollama.
   ```bash
   ollama pull qwen2.5
   ```
3. **Python 3.8+** installed on your system.

## Installation

1. Clone or download this project to your local machine.
2. Install the required Python dependencies:
   ```bash
   pip install streamlit requests PyPDF2 python-docx
   ```

*(Note for Windows ARM64 users: Streamlit requires `pyarrow`, which currently does not have pre-built wheels for ARM64 Windows. It is recommended to use the standard x64 Python via Windows emulation or WSL.)*

## Usage

Before running the application, place any `.pdf` or `.docx` documents you want to query inside a folder named `data` in the project root. The app will automatically create this folder if it doesn't exist when you first run it.

Ensure that the Ollama service is running in the background.

### Option 1: Web Interface (Streamlit)
To run the interactive web interface, use:
```bash
streamlit run streamlit_frontend.py
```
This will open a browser window where you can view loaded documents and chat with the AI.

### Option 2: Command-Line Interface (CLI)
To run the interactive console version, use:
```bash
python rag_local.py
```
Type your question in the terminal and hit enter. Type `quit` or `exit` to stop.

## How It Works

![Workflow](workflow.png)

1. **Document Loading:** The scripts extract text from the provided documents in the `data` folder.
2. **Chunking:** The extracted text is split into overlapping chunks to maintain context.
3. **Retrieval:** When you ask a question, the system uses keyword matching to find the most relevant chunks.
4. **Generation:** The retrieved chunks are combined into a prompt context and sent to the local Qwen2.5 model via Ollama to generate a clear, concise answer.
