## Project Idea

This project implements a **Langchian** ,**RAG** and **LangGraph**. The main goal is to answer user queries using 
Python Practice question PDF.

The pipeline consists of three main steps (nodes):

1. **Loader Node**
   - Loads documents from a source (PDFs, text files, web pages, etc.).
   - Cleans the text to remove unwanted characters or formatting.
   - Stores the cleaned documents in a shared state dictionary.

2. **Retriever Node**
   - Splits the documents into smaller chunks for better retrieval.
   - Creates a vector database(CHroma) using embeddings.
   - Prepares a retriever object that can find the most relevant chunks based on a query.
   - Stores the retriever in the shared state.

3. **QA Node**
   - Takes the user's query and uses the retriever to find relevant document chunks.
   - Passes the query and chunks to LLM to generate an answer.
   - Stores the final answer in the shared state.

## How it Works

- The **state dictionary** (`RAGstate`) is passed through all nodes.
- Each node **updates the state** with new information:
  - `loader_node` adds documents.
  - `retriever_node` adds the retriever.
  - `qa_node` adds the generated answer.
- This allows the pipeline to work **step by step**, keeping all data in one place.
- **LangGraph** is used to orchestrate this pipeline as a **graph workflow**, where each node is connected and the state flows through them automatically.
