# RAG RBAC Assistant

A domain-specific Retrieval-Augmented Generation assistant with Role-Based Access Control (RBAC).

## Overview

This project provides an AI assistant that answers questions using an authorized document knowledge base.

Users can only retrieve information from documents they are permitted to access based on their role and permissions.

## Core Features

* Role-Based Access Control (RBAC)
* JWT-based authentication
* Document ingestion and processing
* Semantic search using vector embeddings
* Qdrant vector database
* Retrieval-Augmented Generation (RAG)
* LLM-powered answers
* FastAPI backend
* Streamlit frontend
* Automated tests for retrieval and access-control logic

## Planned Architecture

```text
User
  │
  ▼
Streamlit Frontend
  │
  ▼
FastAPI API
  │
  ├── Authentication / RBAC
  │
  ├── Document Retrieval
  │       │
  │       ▼
  │    Qdrant
  │
  ▼
LLM
  │
  ▼
Authorized Answer
```

## Technology Stack

* Python 3.11
* FastAPI
* Qdrant
* OpenAI / compatible LLM
* Embeddings
* PostgreSQL or SQLite
* JWT / OAuth2
* Streamlit
* Git / GitHub

## Project Status

Currently under development.

## Development Approach

This project is being developed using an AI-augmented development workflow with an emphasis on understanding, maintainability, security, testing, and professional software-engineering practices.
