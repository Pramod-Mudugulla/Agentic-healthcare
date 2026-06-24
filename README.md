# 🏥 Agentic Healthcare Assistant for Medical Task Automation

An intelligent, agentic medical assistant built using **LangGraph**, **LangChain**, **FAISS RAG**, and **Streamlit**. This project automates clinical workflows such as scheduling, history retrieval, disease-related information lookup, and EHR (Electronic Health Record) updates.

---

## 🚀 Key Features

- **🧠 Task Decomposition & Goal Planning**: Decomposes complex multi-part clinical queries into ordered, sequential sub-tasks.
- **🛠️ Integrated Tool Suite**:
  - **Patient EHR Lookup**: Fetches comprehensive medical history, allergies, and diagnoses.
  - **EHR Update System**: Modifies active conditions, medications, or allergies.
  - **Doctor Availability Registry**: Queries medical specialties and discovers open appointment slots.
  - **Appointment Booking**: Schedules and confirms appointments.
  - **Clinical Summarizer**: Uses LLMs to generate concise patient visit summaries.
  - **Disease Information Search**: Retrieves trusted guidelines from WHO/Medline databases.
- **📚 Retrieval-Augmented Generation (FAISS RAG)**: Performs semantic search over EHR documents using embeddings (OpenAI / HuggingFace) to supply contextual info to the LLM agent.
- **📊 Interactive Streamlit UI**: 
  - **Chat Assistant**: Interactive AI assistant with quick actions.
  - **Patient & Doctor Dashboards**: View records, schedules, and book appointments.
  - **LLMOps Analytics**: Monitor evaluation scores (Jaccard, Keyword match) and tool execution success rates.

---

## 📐 Agent Architecture

The agent runs on a compiled **StateGraph** built with **LangGraph**:

```mermaid
graph TD
    START --> Planner[Node 1: Planner]
    Planner --> RAG[Node 2: RAG Context Injection]
    RAG --> Agent[Node 3: Agent Core LLM]
    Agent --> Router{Should Continue?}
    Router -- Yes (Tools) --> ToolExec[Node 4: Tool Executor]
    ToolExec --> Agent
    Router -- No (End) --> END
```

1. **Planner**: Parses the user request, mapping out a plan containing sub-tasks (`retrieve_patient_context` $\rightarrow$ `find_doctors` $\rightarrow$ `book_appointment` $\rightarrow$ `search_disease_info`).
2. **RAG**: Similarity-searches local FAISS database for contextual patient data and injects it.
3. **Agent Core**: Decides if tools are needed or if the query can be answered directly.
4. **Tools / Router**: Iteratively triggers registered Python tools and feeds results back to the LLM until the goal is met.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Pramod-Mudugulla/Agentic-healthcare.git
cd Agentic-healthcare
```

### 2. Install Dependencies
Make sure you have python 3.10+ installed. Install the required libraries:
```bash
pip install langchain langgraph langchain-openai langchain-community faiss-cpu tiktoken streamlit pandas matplotlib plotly sentence-transformers python-dotenv nbformat
```

### 3. Setup Environment Variables
Set your OpenAI API key in your environment:
- **Windows (CMD)**:
  ```cmd
  set OPENAI_API_KEY=sk-your-key-here
  ```
- **Windows (PowerShell)**:
  ```powershell
  $env:OPENAI_API_KEY="sk-your-key-here"
  ```
- **Linux/macOS**:
  ```bash
  export OPENAI_API_KEY="sk-your-key-here"
  ```

*(Note: The agent has a built-in rule-based fallback mode that operates seamlessly even without a valid API key for local demonstration purposes.)*

---

## 📈 Running the Application

### 1. Compile the Notebook
Run the creator script to generate the Jupyter Notebook:
```bash
python healthcare-creator.py
```
This generates the main Jupyter Notebook: `agentic_healthcare_assistant.ipynb`.

### 2. Streamlit Dashboard App
Run the Streamlit web application:
```bash
streamlit run app.py
```

---

## 🧪 Model Evaluation & LLMOps

The prototype tracks and logs evaluation metrics to measure output relevance:
- **Jaccard Similarity Score**: Checks token overlaps between predicted answers and gold-standard references.
- **Keyword Match Rate**: Ensures key clinical terms (e.g. diagnoses/medications) are captured.
- **Execution Logging**: Logs every tool's success, failure, or fallback state dynamically to draw the Analytics Dashboard.
