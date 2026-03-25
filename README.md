# 🚀 Multi-Agent RAG Chat Application

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-Async-green)
![Next.js](https://img.shields.io/badge/Next.js-Frontend-black)
![LangGraph](https://img.shields.io/badge/LangGraph-Agent%20Orchestration-orange)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-purple)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 🧠 Overview

**AI ChatKit** is a scalable multi-agent conversational AI system built using LangGraph, enabling dynamic agent orchestration, retrieval-augmented generation (RAG), and real-time streaming chat experiences.

It supports custom agents, tool integrations, and collaborative multi-agent workflows, making it ideal for building intelligent AI assistants and production-ready LLM applications.

---

## ✨ Features

- 🤖 Multi-Agent System with customizable behavior logic  
- 🔍 RAG Pipeline using ChromaDB  
- 🧩 Tool Invocation Support  
- ⚡ Async Backend APIs with FastAPI  
- 🌐 Next.js Frontend  
- 📡 Real-Time Streaming (SSE)  
- 🧠 Multi-Agent Collaboration  
- 💾 Local Chat Persistence  

---

## 🏗️ Tech Stack

### Backend
- FastAPI  
- LangGraph  
- ChromaDB  
- Ollama (bge-m3 embeddings)

### Frontend
- Next.js  
- SSE Streaming  

---

## 📂 Project Structure

```
backend/   # FastAPI server, agents, APIs
frontend/  # Next.js UI
```

---

## ⚙️ Setup

### Backend
```
cd backend
pip install uv
uv sync --frozen
source .venv/bin/activate
python app/run_server.py
```

### Frontend
```
cd frontend
pnpm install
pnpm dev
```

App runs at: http://localhost:3000

---

## 🧩 Built-in Agents

- OA Assistant → Knowledge base + employee queries  
- Multi-Agent System:
  - math_agent → math reasoning  
  - code_agent → code generation  
  - general_agent → general tasks  

---

## 📌 Notes

- Requires local Ollama setup for embeddings (bge-m3)
- Supports OpenAI / custom LLM providers via env config
- Extend agents in: backend/app/ai/agent/
