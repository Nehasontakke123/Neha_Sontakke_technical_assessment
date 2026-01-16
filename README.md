# Neha_Sontakke_technical_assessment
# VectorShift Frontend Technical Assessment

This repository contains my submission for the **VectorShift Frontend Technical Assessment**.  
The project demonstrates a React-based pipeline builder with a FastAPI backend for DAG validation.

---

## 🚀 Features

### Frontend (React + React Flow)
- Drag-and-drop pipeline builder
- Abstracted node architecture for easy scalability
- Custom node types: Input, Text, LLM, Output
- Dynamic Text node with variable-based input handles (`{{variable}}`)
- Visual node status indicators (connected / missing input)
- Pipeline health badge (Valid DAG / Cycle Detected)
- Clean, consistent, and user-friendly UI

### Backend (FastAPI)
- Endpoint to parse pipeline data
- Calculates:
  - Number of nodes
  - Number of edges
  - DAG validation (Directed Acyclic Graph)
- Returns structured JSON response to frontend

---

Frontend (React)
└── Pipeline UI (React Flow)
├── Nodes
├── Edges
└── Submit Pipeline
↓
Backend (FastAPI)
└── /pipelines/parse
├── Node count
├── Edge count
└── DAG validation


---

## ▶️ How to Run Locally

### Frontend
```bash
cd frontend
npm install
npm start


cd backend
uvicorn main:app --reload


## 🧠 Architecture Overview

