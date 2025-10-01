# Backend & Agent Layer Documentation

This document describes the backend architecture and logic for the AI coding assistant. It serves as a personal reference to keep development scoped and ensure all workflows are implemented correctly. The backend is a **monolithic Spring Boot application** that handles API requests, orchestrates agent actions, and communicates with the data layer.

---

## 1. Architecture & Dependencies

- **Language & Framework:** Java 21+ with Spring Boot 3.  
- **Agent Orchestration:** LangChain4j.  
- **Purpose:** Expose REST API to frontend, handle indexing, chat, and code comprehension workflows.

### Key Dependencies (`pom.xml`)
- **`spring-boot-starter-web`**: RESTful endpoints.  
- **`langchain4j`**: Orchestration of LLMs and RAG pipelines.  
- **`langchain4j-spring-boot-starter`**: Simplifies integration in Spring.  
- **`milvus-sdk-java`**: Interacts with Milvus vector DB.  
- **`spring-boot-starter-data-mongodb`**: Connects to MongoDB.

### Project Structure
- **`config/`**: Beans for configuration and service setup.  
- **`controller/`**: API endpoints (`AgentController`).  
- **`service/`**: Business logic, central `AgentService`.  
- **`dto/`**: Request and response objects.  
- **`tools/`**: Agent tools (search, file reading, etc.).

---

## 2. API Endpoints

Endpoints are organized by workflow.

### 2.1 Indexing Workflow

#### `POST /api/index`
- **Purpose:** Index user files in Milvus.  
- **Request Body:**

```json
[
  {
    "filePath": "src/main/java/com/example/UserDAO.java",
    "fileContent": "public class UserDAO { ... }"
  }
]
```

- **Success Response (`202 Accepted`):**

```json
{
  "status": "Indexing started",
  "fileCount": 1
}
```

---

### 2.2 Chat Workflow

#### `POST /api/chat`
- **Purpose:** Handle a user query, perform RAG, return response.  
- **Request Body:**

```json
{
  "conversationId": "convo_12345",
  "message": "How does the UserDAO class handle database connections?"
}
```

- **Success Response (`200 OK`):**

```json
{
  "reply": "The UserDAO class uses a direct JDBC connection. It is recommended to refactor this to use a try-with-resources statement for better resource management.",
  "sources": [
    "src/main/java/com/example/UserDAO.java"
  ]
}
```

---

## 3. Agent Logic & Workflow

### 3.1 Indexing Workflow
1. **Receive Files:** Controller sends files to `AgentService`.  
2. **Chunking:** `CodeChunker` splits each file into logical segments (methods/classes).  
   - **Chunk size:** ~512–1024 tokens.  
   - **Overlap:** 10–20% to maintain context.  
3. **Embedding:** Each chunk sent to embedding model via LangChain4j.  
4. **Storage:** Persist embeddings, source code, file path, start/end lines, and file hash in Milvus `code_chunks` collection.

### 3.2 Chat Workflow (RAG)
1. **Receive Query:** Message received in `AgentService`.  
2. **Embed Query:** Convert message into vector embedding.  
3. **Search:** `MilvusSearchTool` finds top-k relevant code chunks.  
4. **Construct Prompt:** Combine user query with retrieved code chunks.  
5. **Generate Response:** Send prompt to LLM for answer.  
6. **Return Answer:** Forward generated response to frontend.  

---

## 4. Tool Library

### Phase 1 Tools (Read-Only)
- **`MilvusSearchTool`**
  - *Input:* Natural language query.  
  - *Action:* Embeds query and performs similarity search against Milvus.  
  - *Output:* List of `source_code` snippets.
- **`FileReadTool`**
  - *Input:* File path.  
  - *Action:* Reads original file content from user's project.  
  - *Output:* File content.

### Phase 3 Tools (Read-Write)
- Not documented here; will be implemented later with approval workflow.

---

## 5. Configuration (`application.yml`)
```yml
langchain4j:
  chat-model:
    provider: open-ai
    open-ai:
      api-key: ${OPENAI_API_KEY}
      model-name: gpt-4-turbo

spring:
  data:
    mongodb:
      uri: mongodb://localhost:27017/agent_db

milvus:
  host: localhost
  port: 19530
```

**Notes:**  
- `OPENAI_API_KEY` is environment-provided.  
- MongoDB URI points to local instance `agent_db`.  
- Milvus host/port must match the running Milvus server.  

---

## 6. Design Rationale

- **Spring Boot:** Rapid setup of REST API and service beans; strong Java ecosystem support.  
- **LangChain4j:** Handles orchestration, RAG pipelines, and embedding management in Java.  
- **Monolithic:** Easier to maintain early-stage project; all services in one deployable app.  

---
