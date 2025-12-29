# Local RAG Chatbot Using n8n + Ollama + Qdrant

A fully local and privacy-friendly AI Chatbot that supports:

✔ PDF Upload

✔ Document Chunking + Vector Storage

✔ Retrieval-Augmented Generation (RAG)

✔ Queries answered using your private documents

✔ 100% offline — data stays on your computer

---

## Tech Stack


| Component                  | Purpose                                                        |
| ---------------------------- | ---------------------------------------------------------------- |
| **n8n**                    | Workflow automation + UI for PDF upload & chatting             |
| **Ollama**                 | Runs local LLMs (e.g.,`embeddinggemma:latest`, `llama3.2:3b `) |
| **Qdrant (Docker)**        | Vector database storing document embeddings                    |
| **Ollama Embedding Model** | Converts documents and queries into vectors                    |

---

## Features


| Functionality                             | Workflow                |
| ------------------------------------------- | ------------------------- |
| Upload PDFs → Process → Store in Qdrant | `upload_documents.json` |
| Chat with context-aware responses         | `chatbot.json`          |

---

## Installation

### 1. Start Qdrant (On Docker)

Create and run `docker-compose.yml`

```yaml
version: "3.9"
services:
  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    ports:
      - "6333:6333"
      - "6334:6334"
    volumes:
      - /Users/rashtecq/qdrant_storage:/qdrant/storage
    restart: unless-stopped
```

Note: Here, you can create a local storage (/Users/rashtecq/qdrant_storage) on your computer which will be  mapped in qdrant container (/qdrant/storage)

## 2. Go to that location where you have docker-compose.yaml and execute below command

```bash
docker-compose up -d
```

### 2. Install Ollama and pull needed Models (LLMs)

https://docs.ollama.com/quickstart

You can use any embedding model. Here, I'have used

```
1. embeddinggemma:latest - for embeding
2. llama3.2:3b  - for chat
```

### 3. Install and configure n8n

I have self hosted n8n. you can refer this [link](https://docs.n8n.io/hosting/installation/docker/#prerequisiteshttps:/)

or you can take reference from my n8n docker-compose.yaml

```yaml
ervices:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: n8n
    ports:
      - "5678:5678"
    environment:
      GENERIC_TIMEZONE: "Europe/Stockholm"
      WEBHOOK_URL: "https://n8n.rashtecq.online"
      TZ: "Europe/Stockholm"
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"
      N8N_RUNNERS_ENABLED: "true"
    volumes:
      - /Users/rashtecq/n8n:/home/node/.n8n
    restart: unless-stopped
    networks:
      - cloudflared

networks:
  cloudflared:
    external: true  # Uses an existing network
```

Note: Here, in my docker-compose.yaml, pay notice to WEBHOOK_URL. This helps us to access n8n over internet and communicate with other services.

## n8n workflows

**Workflow 1: Upload PDFs → Qdrant**

Purpose: Store user’s documents for later retrieval.

![](assets/20251229_211222_workflow-1.png)

Node-by-node explanation


| Node                                 | Role                                         |
| -------------------------------------- | ---------------------------------------------- |
| **Webhook / Form Trigger**           | Accepts user-uploaded PDF files              |
| **Default Data Loader (PDF Loader)** | Reads & extracts text from PDF               |
| **Text Splitter** (optional)         | Splits text into chunks for better retrieval |
| **Ollama Embeddings**                | Converts text into numeric vectors           |
| **Qdrant Vector Store — Upsert**    | Stores vectors + metadata into Qdrant        |

> Every time a PDF is uploaded → Data gets embedded → Inserted into Vector DB

## NODES

### Form Trigger Node

When you execute this workflow, it'll open up a form to upload your pdf file/files.

![alt text](assets/screenshots/Form_Trigger.png)

### Qdrant Vector Store Node

![alt text](assets/screenshots/Quadrant_Vector_Store.png)

### Ollama Embeddings Node

![alt text](assets/screenshots/Embeddings_Ollama.png)

### Default Data Loader (PDF Loader) Node

![alt text](assets/screenshots/Default_Data_Loader.png)

**Workflow 2: AI Chatbot With RAG**

Purpose: User sends a question → Retrieve best matching text → AI responds with context
When you execute this workflow, it'll open up a chat box, and you can ask your queries.

![alt text](assets/screenshots/workflow-2.png)

#### Node-by-node explanation


| Node                             | Role                                            |
| ---------------------------------- | ------------------------------------------------- |
| **Chat Trigger / Webhook**       | Receives chat messages                          |
| **Qdrant Vector Store — Query** | Finds similar vectors to user’s query          |
| **Ollama Embeddings**            | Create embedding for the query before search    |
| **AI Agent (LLM)**               | Generates final enriched answer                 |
| **Simple Memory (optional)**     | Keeps chat history for multi-turn conversations |

### Flow

```yaml
User question → Embedding → Semantic Search (Qdrant) → Retrieved Context + LLM → Answer
```

## NODES

### AI Agent  Node

![alt text](assets/screenshots/AI_Agent.png)

### Ollama (LLM) Node

![alt text](assets/screenshots/ollama_node.png)

### Simple Memory Node

![alt text](assets/screenshots/simple_memory_node.png)

### Qdrant Vector Store

![alt text](assets/screenshots/Qdrant_Vector_Datastore.png)

### Embeddings ollama

![alt text](assets/screenshots/Embeddings_ollama_workflow2.png)



Note: I have made my this local solution available over the internet using cloudflare tunnel and bought domains. If you wish to access your Form and chat from anywhere then you can have similar approach.


📜 License

MIT — free to use and modify.

Community & Pull Requests welcome!
