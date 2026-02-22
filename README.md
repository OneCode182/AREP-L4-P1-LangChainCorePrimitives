# LangChain LLM Chain — Basics

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0.3+-1C3C3C?logo=langchain&logoColor=white)
![GitHub Models](https://img.shields.io/badge/GitHub%20Models-gpt--4o--mini-24292e?logo=github&logoColor=white)

> Foundational LangChain tutorial: model initialization, prompt templates, LCEL chains, and streaming using **GitHub Models** (Free for Students).

---

## Table of Contents

- [LangChain LLM Chain — Basics](#langchain-llm-chain--basics)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Project Structure](#project-structure)
  - [Architecture](#architecture)
    - [Key Components](#key-components)
  - [Setup \& Installation](#setup--installation)
    - [Prerequisites](#prerequisites)
    - [Install Dependencies](#install-dependencies)
    - [Run the Notebook](#run-the-notebook)
  - [Notebook Walkthrough](#notebook-walkthrough)
  - [Theoretical Background](#theoretical-background)
    - [Why GitHub Models?](#why-github-models)
    - [LangChain Expression Language (LCEL)](#langchain-expression-language-lcel)
  - [References](#references)
  - [Author](#author)

---

## Overview

This repository demonstrates the fundamentals of **LangChain** — the leading framework for building LLM-powered applications. The notebook walks through core abstractions: chat models, prompt templates, output parsers, and the **LangChain Expression Language (LCEL)** for composing chains.

> [!IMPORTANT]
> This project leverages **GitHub Models** to provide free access to `gpt-4o-mini` for students with GitHub Pro/Education. This is the first of two repositories for Lab 04.

| Aspect | Description |
| :--- | :--- |
| **Domain** | Natural Language Processing |
| **Task** | LLM Chain Construction |
| **Method** | Prompt Templates + LCEL Chaining |
| **LLM** | `gpt-4o-mini` via GitHub Models |
| **Auth** | GitHub Personal Access Token (PAT) |

---

## Project Structure

```text
/
├── README.md
├── .gitignore
├── langchain_llm_chain.ipynb
└── src/
    ├── lab04-moodle.md
    └── requirements.txt
```

---

## Architecture

The notebook demonstrates the standard LangChain pipeline integrated with GitHub's inference endpoint:

```text
Input Variables
      │
      ▼
┌─────────────────┐
│ ChatPromptTemplate │  ← System + Human messages with placeholders
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   ChatOpenAI    │  ← gpt-4o-mini via models.inference.ai.azure.com
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ StrOutputParser │  ← Extracts string content from AIMessage
└────────┬────────┘
         │
         ▼
    Final String Output
```

### Key Components

| Component | Role | Configuration |
| :--- | :--- | :--- |
| **Model** | LLM inference | `ChatOpenAI` with `base_url` pointing to GitHub Models |
| **Prompt** | Template with variables | `ChatPromptTemplate` using `{input}` placeholders |
| **Parser** | Content extractor | `StrOutputParser` for clean string delivery |
| **Chain** | Pipeline | Composed via the `|` (pipe) operator |

---

## Setup & Installation

### Prerequisites

- **Python 3.11+**
- **Fine-grained GitHub Token** ([Generate here](https://github.com/settings/tokens?type=beta))
  - Permissions: **Account permissions -> Models -> Read** (GitHub Models access).

### Install Dependencies

```bash
pip install -r src/requirements.txt
```

### Run the Notebook

```bash
jupyter notebook langchain_llm_chain.ipynb
```

> [!TIP]
> The notebook uses `getpass.getpass()` to securely prompt for your `github_pat_...`. This ensures your token is never hardcoded or saved in the notebook file.

---

## Notebook Walkthrough

| # | Section | Purpose | Actual Output (Example) |
| :--- | :--- | :--- | :--- |
| **1** | **Setup** | Installs dependencies and configures the GitHub Token via environment variables. | `"GitHub Token configured."` |
| **2** | **Init Model** | Initializes `ChatOpenAI` pointing to the GitHub Inference endpoint. | `"Model initialized via GitHub Models: gpt-4o-mini"` |
| **3** | **Direct Invoke** | Sends a `SystemMessage` (Translator) and `HumanMessage` to verify pure model connectivity. | `"'I love programming.' in French is 'J'adore programmer.'"` |
| **4** | **Prompt Templates** | Uses variable injection (`input_language`, `output_language`) to create structured prompts. | `[SystemMessage(content='You are...'), HumanMessage(content='I love programming.')]` |
| **5** | **LCEL Chain** | Pipelines **Prompt → Model → Parser**. Converts a full logic block into a single object. | `"A aprendizagem de máquina é o futuro da engenharia de software."` |
| **6** | **Multi-lang** | Iterates over a list of languages using the same chain to demonstrate reusability. | `French: L'intelligence artificielle...`, `Japanese: 人工知能は...`, etc. |
| **7** | **Streaming** | Uses the `.stream()` method to display real-time tokens instead of waiting for full generation. | `"Streaming response: 재빠른 갈색 여우가 게으른 개를 넘는다."` |

---

## Theoretical Background

### Why GitHub Models?

For Students/Research, GitHub Models provides a high-availability proxy for testing state-of-the-art models (OpenAI, Anthropic, Meta) without needing independent billing setup for each provider.

### LangChain Expression Language (LCEL)

LCEL enables declarative chain composition:

```python
chain = prompt_template | model | output_parser
```

This syntax simplifies the development of complex RAG pipelines where data must pass through multiple transformation stages (retrieval, filtering, formatting) before reaching the LLM.

---

## References

1. GitHub Models Documentation. [Inference API](https://docs.github.com/en/site-policy/github-terms/github-models-terms-of-service).
2. LangChain Documentation. [LCEL Guide](https://python.langchain.com/docs/concepts/lcel/).
3. OpenAI API Reference. [Chat Completions](https://platform.openai.com/docs/guides/chat-completions).

---

## Author

**Sergio Andrey Silva Rodriguez**  
*Systems Engineering Student*  
Escuela Colombiana de Ingeniería Julio Garavito

---

<details>
<summary>License</summary>

This project is for educational purposes as part of the AREP course at Escuela Colombiana de Ingenieria Julio Garavito.

</details>
