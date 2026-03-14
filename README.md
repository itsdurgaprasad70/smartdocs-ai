# SmartDocs AI – Semantic Search & RAG System

## Project Overview

SmartDocs AI is an AI-powered document search and question-answering system built using semantic search and Retrieval-Augmented Generation (RAG).

Traditional keyword search cannot understand the meaning of queries. This project solves that problem using vector embeddings to retrieve semantically relevant documents.

The system converts documents into vector embeddings and stores them in a vector database. When a user asks a question, the system retrieves the most relevant documents and generates a contextual answer.

This project demonstrates how vector databases can power modern AI applications such as semantic search, recommendation systems, and generative AI workflows.

---

## Problem Statement

Searching large collections of documents using keyword matching often returns inaccurate results because it does not understand context or meaning.

The goal of this project is to build an AI-powered search system that:

• Understands the semantic meaning of user queries  
• Retrieves the most relevant information  
• Generates intelligent responses  

---

## Features

• Document embedding generation  
• Semantic similarity search  
• Retrieval Augmented Generation (RAG) pipeline  
• AI-powered document question answering  
• Interactive UI for document input and queries  

---

## Tech Stack

Programming Language  
Python

Frontend  
Streamlit

Embedding Model  
Sentence Transformers

Vector Search  
Vector similarity search using embeddings

AI Architecture  
Semantic Search + RAG Pipeline

---

## System Architecture

User Query  
↓  
Generate Query Embedding  
↓  
Vector Similarity Search  
↓  
Retrieve Relevant Documents  
↓  
Generate AI Response  

---

## How the System Works

1. Documents are added by the user through the interface.
2. The system converts documents into embeddings using a transformer model.
3. Embeddings are stored in a vector store.
4. When a user asks a question, the query is also converted into an embedding.
5. The system performs vector similarity search to find relevant documents.
6. Retrieved documents are used as context to generate a response.

---

## Project Structure
