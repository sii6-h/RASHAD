<p align="center">
  <img src="logo.png" alt="RASHAD Logo" width="600">
</p>


# 🌿 RASHAD | رَشَد

### AI-Powered Household Sustainability Assistant

**Smarter Consumption. Sustainable Homes. Better Future.**

---

## 📌 Project Overview

**RASHAD (رَشَد)** is a bilingual AI-powered assistant designed to help households in Saudi Arabia optimize electricity and water consumption and adopt more sustainable daily habits.

The project combines **Generative AI**, **Retrieval-Augmented Generation (RAG)**, and **Function Calling** to deliver practical, source-grounded recommendations based on trusted Saudi resources.

RASHAD aims to make household sustainability more accessible through an intuitive, interactive, and bilingual experience.

---

## 🎯 Project Objectives

- Promote responsible electricity and water consumption.
- Raise awareness of sustainable household practices.
- Provide reliable, source-grounded recommendations.
- Support both Arabic and English conversations.
- Help users estimate potential consumption savings.
- Reduce hallucinations and unsupported AI-generated information.
- Support sustainability objectives aligned with Saudi Vision 2030.

---

## ✨ Key Features

- **Bilingual AI Assistant:** Supports Arabic and English.
- **Retrieval-Augmented Generation (RAG):** Retrieves relevant information from a curated knowledge base.
- **Source Citations:** Provides references to support recommendations.
- **Function Calling:** Performs electricity and water savings calculations.
- **Conversation Context:** Supports follow-up questions and contextual interactions.
- **Structured Outputs:** Uses validation to improve response consistency.
- **Safety Guardrails:** Includes personal information masking and prompt injection safeguards.
- **Safe Abstention:** Avoids unsupported answers when sufficient evidence is unavailable.
- **Interactive Interface:** Provides a responsive Gradio interface with an animated introduction and a distinctive Saudi-inspired visual identity.

---

## 🏗️ System Architecture

The system follows a structured workflow:

1. Receive the user's question.
2. Apply input processing and safety checks.
3. Retrieve relevant knowledge using semantic similarity search.
4. Select and execute appropriate tools when needed.
5. Generate a context-aware response using the language model.
6. Validate structured outputs and source citations.
7. Present the final response through the interactive interface.

### Workflow

```mermaid
flowchart TD
    A[User Input] --> B[Safety and Input Processing]
    B --> C[Knowledge Retrieval]
    C --> D[LLM and Tool Orchestration]
    D --> E[Response Generation]
    E --> F[Output and Citation Validation]
    F --> G[Gradio User Interface]
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **Python** | Core programming language |
| **Google Colab** | Development and execution environment |
| **Groq** | Language model inference |
| **GPT-OSS 20B** | Large language model |
| **LangChain** | RAG and tool orchestration |
| **Sentence Transformers** | Multilingual text embeddings |
| **ChromaDB** | Vector database and similarity search |
| **Pydantic** | Structured data validation |
| **Gradio** | Interactive user interface |
| **FastAPI** | API endpoints |
| **Pytest** | Automated testing |

---

## 📚 Knowledge Base

RASHAD includes **12 curated bilingual knowledge records** referencing trusted Saudi sources.

The knowledge base covers:

- Household electricity conservation.
- Air conditioning and cooling efficiency.
- Energy-efficient household appliances.
- Sustainable lighting practices.
- Household water conservation.
- Water leakage detection and prevention.

Each knowledge record includes a unique identifier, bilingual content, and a source reference.

The assistant is designed to retrieve relevant evidence before generating recommendations.

---

## ⚙️ Function Calling

RASHAD integrates dedicated tools to support practical household sustainability tasks.

| Tool | Description |
|---|---|
| **Knowledge Retrieval** | Retrieves relevant sustainability guidance |
| **Electricity Savings Calculator** | Estimates electricity consumption savings in kWh |
| **Water Savings Calculator** | Estimates water consumption savings in cubic metres |

Tool inputs are validated before execution, and missing information is requested when necessary.

---

## 🚀 Installation and Usage

The project is designed to run directly in **Google Colab**.

### Step 1 — Open the Notebook

Download the `.ipynb` file from this repository and open it in Google Colab.

### Step 2 — Configure the API Key

1. Obtain your own API key from the Groq Console.
2. Open the **Secrets** panel in Google Colab.
3. Create a new secret named `GROQ_API_KEY`.
4. Paste your personal API key as its value.
5. Enable notebook access to the secret.

### Step 3 — Run the Project

1. Run the notebook cells in order.
2. Wait for the required libraries and models to load.
3. Open the generated Gradio application link.
4. Start interacting with RASHAD in Arabic or English.

All required package installation commands are included in the notebook.

---

## 🔐 API Key Security and Privacy

> **Important:** The Groq API key is intentionally not included in this public repository.

API keys are private and sensitive authentication credentials associated with individual accounts.

For security and privacy reasons, the developer's personal API key cannot be shared, embedded in the source code, or uploaded to GitHub.

Anyone wishing to run this project must obtain their own Groq API key and configure it securely through Google Colab Secrets.

The absence of a personal API key from this repository is an intentional security measure, not a missing project component.

**Never expose API keys, passwords, or other sensitive credentials in public repositories.**

---

## 🧪 Evaluation and Testing

The project includes a **Golden Dataset of 40 evaluation cases** designed to assess different aspects of the assistant's behavior.

### Evaluation Categories

- Knowledge retrieval.
- Citation accuracy.
- Calculation accuracy.
- Tool selection and execution.
- Missing information handling.
- Out-of-scope questions.
- Safe abstention.
- Prompt injection resistance.
- Personal information masking.

### Testing Results

| Evaluation Component | Result |
|---|---|
| Golden Dataset | 40 cases |
| Offline Pytest | 13/13 passed |
| Local API smoke tests | Passed |
| Knowledge base | 12 records |
| Gradio interface | Successfully launched |
| Live comparative evaluation | Interrupted by provider rate limits |

### Comparative Evaluation

The evaluation framework compares two retrieval distance thresholds:

- **Baseline threshold:** 0.65
- **Alternative threshold:** 0.75

The framework includes checkpoint-based recovery and retry mechanisms to handle temporary provider errors.

### Evaluation Limitations

During live testing, Groq API rate limits interrupted the comparative evaluation.

Consequently, a reliable final accuracy score, optimal retrieval threshold, and token-based cost estimate could not be established.

Incomplete or provider-affected results are not presented as verified final performance metrics.

---

## 🛡️ Safety and Responsible AI

RASHAD incorporates responsible AI practices, including:

- **Privacy Protection:** Personal information masking.
- **Scope Control:** Restricting responses to household sustainability topics.
- **Prompt Injection Safeguards:** Best-effort protection against malicious instructions.
- **Input Validation:** Checking tool arguments before execution.
- **Output Validation:** Validating structured responses.
- **Grounded Generation:** Using retrieved evidence to support recommendations.
- **Safe Abstention:** Avoiding unsupported claims.

These safeguards aim to improve reliability, transparency, and responsible AI usage.

---

## ⚠️ Current Limitations

- The knowledge base currently contains a limited number of records.
- Live responses depend on Groq API availability and usage limits.
- The final comparative live evaluation remains incomplete.
- Sustainability recommendations require periodic source verification.
- Consumption savings are estimates based on available inputs and assumptions.

---

## 🔮 Future Improvements

- Expand the knowledge base with additional official Saudi resources.
- Complete the live comparative evaluation.
- Improve retrieval accuracy and citation verification.
- Enhance conversation context management.
- Support a wider range of Arabic dialects.
- Introduce more advanced household sustainability calculators.
- Improve deployment reliability and scalability.

---

## 🇸🇦 Acknowledgment

**This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at SDAIA Academy.**
- Submitted by: Shmookh Almoliafai — academy: @SDAIAAcademy
---

<p align="center">
  <strong>رَشَد | RASHAD</strong>
  <br>
  Smarter Consumption. Sustainable Homes. Better Future.
  <br>
  🌿
</p>
@SDAIAAcademy
