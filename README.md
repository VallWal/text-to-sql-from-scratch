Building a Text-to-SQL pipeline from scratch in Python to understand how it works, covering schema inspection, natural-language-to-SQL generation, SQL validation, query execution, and LLM-based answer generation.

This project is about learning how Text-to-SQL works by building the full pipeline from scratch in Python.

Instead of using higher-level frameworks like LangChain or LangGraph, each step is implemented independently to better understand what is happening under the hood.

The project covers:

SQLite database creation from structured product data
Database schema inspection
Natural language question processing
SQL query generation with an LLM
SQL validation and safety checks
SQL execution against SQLite
Result formatting
LLM-based answer generation
Evaluation of SQL and answer quality

As a practical use case, it uses publicly available Hilti product data stored in a SQLite database. Users can ask product-related questions in natural language, which are translated into SQL queries, executed against the database, and returned as clear answers.

The goal is to understand how an LLM can reliably interact with structured data, and how this approach differs from using RAG for unstructured documents.
