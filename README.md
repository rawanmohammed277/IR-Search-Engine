# IR Search Engine 🔎

## Information Retrieval Search Engine with RAG

### 📌 Project Overview

IR Search Engine is an Information Retrieval project designed to search and retrieve relevant information from uploaded documents.

The system allows users to upload multiple documents, enter search queries, and retrieve the most relevant documents ranked according to their relevance.

It also integrates **Retrieval-Augmented Generation (RAG)** to provide intelligent answers based on the retrieved document content.

### 🎯 Project Objectives

- Build a document-based search engine.
- Extract and process text from uploaded documents.
- Apply text preprocessing and tokenization.
- Build an Inverted Index and Positional Index.
- Support efficient document retrieval and phrase searching.
- Rank search results using TF-IDF and Cosine Similarity.
- Integrate RAG for context-based question answering.
- Evaluate the performance of the retrieval system.

### ⚙️ Main Features

- **Document Processing:** Extract text from uploaded documents.
- **Text Preprocessing:** Tokenization, normalization, stop-word removal, and stemming.
- **Indexing:** Build Inverted and Positional Indexes.
- **Query Processing:** Process user queries and support phrase searching.
- **Ranked Retrieval:** Retrieve and rank documents using TF-IDF and Cosine Similarity.
- **RAG Integration:** Generate answers based on retrieved document content.
- **Evaluation:** Measure retrieval performance using evaluation metrics.

### 🛠️ Technologies & Tools

- Python
- Google Colab
- Git & GitHub
- NLP Libraries
- TF-IDF
- Cosine Similarity
- Information Retrieval Techniques
- RAG
- Streamlit (for the user interface)

### 🔄 System Workflow

1. Upload documents.
2. Extract text from documents.
3. Preprocess and tokenize the extracted text.
4. Build the document indexes.
5. Enter a search query.
6. Retrieve matching documents.
7. Rank results by relevance.
8. Use RAG to generate context-based answers.
9. Evaluate the retrieval results.

### 📂 Project Structure

```text
IR-Search-Engine/
│
├── IR_Search_Engine.ipynb
├── data/
│   └── sample_documents/
│
├── requirements.txt
├── README.md
└── .gitignore
```

### 👥 Team Members

This project is developed collaboratively by a team of eight members as part of an Information Retrieval course project.

---

**Course:** Information Retrieval (IR)  
**Project:** Document Search Engine with Ranked Retrieval and RAG
