# 📄 DocuMind AI
### Intelligent PDF Document Analysis & RAG-Based Chatbot
 
DocuMind AI is a Streamlit-based Generative AI application that allows users to upload PDF documents, extract information, generate summaries, and ask questions using Retrieval-Augmented Generation (RAG).
 
The application uses LangChain, ChromaDB, and an OpenAI-compatible Generative AI API to retrieve relevant document information and generate context-aware responses.
 
---
 
## 🚀 Features
 
- 📂 Upload and process PDF documents
- 📖 Preview uploaded PDFs
- 🔍 Extract text from PDF files
- 🧩 Split documents into smaller text chunks
- 🧠 Generate vector embeddings
- 🗄️ Store embeddings using ChromaDB
- 🤖 Ask questions about uploaded documents
- 📝 Generate document summaries
- 💬 Maintain conversation history
- 🎯 Display document retrieval similarity scores
- 🌙 Switch between dark and light themes
- 📊 View document statistics
- ⬇️ Download uploaded documents
 
---
 
## 🛠️ Tech Stack
 
| Technology | Purpose |
|------------|---------|
| Python | Backend programming |
| Streamlit | Web application interface |
| LangChain | RAG pipeline orchestration |
| PyPDFLoader | PDF text extraction |
| RecursiveCharacterTextSplitter | Document chunking |
| OpenAIEmbeddings | Vector embedding generation |
| ChatOpenAI | LLM integration |
| ChromaDB | Vector database |
| python-dotenv | Environment variable management |
| streamlit-pdf-viewer | PDF preview |
 
---
 
## 🏗️ Project Architecture
 
```text
                  User
                   |
                   v
            Streamlit Interface
                   |
                   v
              PDF Upload
                   |
                   v
              PyPDFLoader
                   |
                   v
          Document Text Extraction
                   |
                   v
      RecursiveCharacterTextSplitter
                   |
                   v
             OpenAIEmbeddings
                   |
                   v
              ChromaDB
                   |
                   v
               Retriever
                   |
                   v
              User Question
                   |
                   v
        Relevant Document Chunks
                   |
                   v
          LangChain Prompt Template
                   |
                   v
           ChatOpenAI / GenAI API
                   |
                   v
             AI Response
```
 
---
 
## 📁 Project Structure
 
```text
sprint_project/
│
├── documind.py
├── requirements.txt
├── .env
├── .gitignore
└── README.md
```
 
**Note:** The application uses a single Python file, `documind.py`. Separate frontend and backend files are not required.
 
---
 
## ⚙️ Installation and Setup
 
### 1. Clone the Repository
 
```bash
git clone <your-repository-url>
cd sprint_project
```
 
### 2. Create a Virtual Environment
 
```bash
python -m venv .venv
```
 
### 3. Activate the Virtual Environment
 
**Windows PowerShell:**
 
```powershell
.\.venv\Scripts\Activate.ps1
```
 
**Linux / macOS:**
 
```bash
source .venv/bin/activate
```
 
### 4. Install Dependencies
 
```bash
python -m pip install -r requirements.txt
```
 
If `requirements.txt` has not been created yet, install the dependencies manually:
 
```bash
python -m pip install streamlit streamlit-pdf-viewer python-dotenv langchain-openai langchain-community langchain-text-splitters langchain-chroma langchain-core chromadb pypdf
```
 
---
 
## 🔐 Environment Configuration
 
Create a `.env` file in the project root directory.
 
```env
GENAI_API_KEY="your_api_key_here"
GENAI_BASE_URL="your_openai_compatible_api_endpoint"
GENAI_MODEL="your_chat_model_identifier"
GENAI_EMBEDDING_MODEL="your_embedding_model_identifier"
```
 
The API endpoint must support the configured chat and embedding models.
 
**Security:** Never upload your actual API key or `.env` file to GitHub.
 
Add the following to `.gitignore`:
 
```gitignore
.env
.venv/
venv/
__pycache__/
*.pyc
```
 
---
 
## ▶️ Run the Application
 
From the project root directory, execute:
 
```bash
python -m streamlit run documind.py
```
 
The application should open in your browser at:
 
http://localhost:8501
 
---
 
## 📖 How to Use
 
### Step 1: Upload a PDF
 
Select a PDF document using the file uploader in the sidebar.
 
### Step 2: Process the Document
 
Click **Process Document**.
 
The application:
 
1. Reads the uploaded PDF.
2. Extracts text using PyPDFLoader.
3. Splits the extracted text into chunks.
4. Generates embeddings.
5. Stores document vectors in ChromaDB.
 
### Step 3: Ask Questions
 
After successful processing, enter questions in the chat interface.
 
Example questions:
 
```text
Summarize this document in five bullet points.
 
What are the main topics discussed?
 
Explain the important concepts.
 
What conclusions are presented?
 
List the key findings from the document.
```
 
### Step 4: View Results
 
The application displays:
 
- AI-generated answers
- Retrieved document similarity scores
- Conversation history
- Document statistics
- PDF preview
 
---
 
## 🧠 How RAG Works
 
Retrieval-Augmented Generation (RAG) combines document retrieval with a Large Language Model.
 
### Document Processing
 
```text
PDF
 |
 v
Text Extraction
 |
 v
Text Chunking
 |
 v
Embedding Generation
 |
 v
ChromaDB Vector Storage
```
 
### Question Answering
 
```text
User Question
 |
 v
Question Embedding
 |
 v
Similarity Search
 |
 v
Relevant Document Chunks
 |
 v
Prompt Construction
 |
 v
Large Language Model
 |
 v
Generated Answer
```
 
RAG helps the language model answer questions using relevant information retrieved from uploaded documents.
 
---
 
## 📊 Dashboard Metrics
 
DocuMind AI displays the following metrics:
 
| Metric | Description |
|--------|-------------|
| Words | Total extracted words |
| Chunks | Number of generated text chunks |
| Pages | Total PDF pages |
| Questions | Number of questions asked |
| Similarity | Retrieval similarity percentage |
 
The similarity score indicates how closely a retrieved document chunk matches the query. It is not a measure of answer accuracy.
 
---
 
## ⚠️ Limitations
 
- Scanned PDFs may require OCR before text extraction.
- Large documents may require additional processing time.
- The embedding model must be available through the configured API.
- API usage may be subject to rate limits and access permissions.
- Generated responses may contain inaccuracies.
- Long-document summaries may be incomplete when only a subset of chunks is retrieved.
- Document contents may be transmitted to the configured API provider during embedding generation and question answering.
 
---
 
## 🔮 Future Enhancements
 
- Support multiple PDF uploads
- Add OCR for scanned documents
- Implement document-wide summarization
- Add citations linking answers to PDF pages
- Support DOCX and TXT files
- Add conversation export
- Implement hybrid search
- Add reranking for improved retrieval
- Improve error handling and API diagnostics
- Deploy the application to an approved hosting environment
 
---
 
## 👨‍💻 Development
 
DocuMind AI is a Python-based project developed to explore practical applications of:
 
- Generative AI
- Large Language Models
- Retrieval-Augmented Generation
- Semantic Search
- Vector Databases
- Document Question Answering
- Streamlit Application Development
 
---
 
## 📝 License
 
No open-source license has been specified for this project.
 
All rights are reserved unless a license is added by the repository owner.
