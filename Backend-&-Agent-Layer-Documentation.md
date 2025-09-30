# Backend & Agent Layer Documentation

This document describes the architecture and logic of the backend server, which acts as the "brain" of the application. It is a monolithic Spring Boot application responsible for handling API requests, orchestrating the agent's actions, and communicating with the data layer.

---

### 1. Architecture & Dependencies

The backend is built using **Java 21+** and **Spring Boot 3**. This single application exposes a REST API for the frontend and contains all the core agentic logic, powered by the **LangChain4j** library.

#### Key Dependencies (`pom.xml`):
-   **`spring-boot-starter-web`**: For exposing RESTful API endpoints.
-   **`langchain4j`**: The core library for agent orchestration, LLM integration, and RAG pipelines.
-   **`langchain4j-spring-boot-starter`**: Simplifies LangChain4j configuration within a Spring environment.
-   **`milvus-sdk-java`**: The official Java client for interacting with Milvus.
-   **`spring-boot-starter-data-mongodb`**: For connecting to and interacting with MongoDB.

#### Project Structure:
-   **`config/`**: Contains configuration beans for tools and services.
-   **`controller/`**: For API endpoints (`AgentController`).
-   **`service/`**: For business logic, including the central `AgentService`.
-   **`dto/`**: Data Transfer Objects for the API contract.
-   **`tools/`**: Self-contained classes that represent agent tools.

---

### 2. API Contract

The backend exposes the following RESTful endpoints for the frontend to consume.

#### `POST /api/index`
-   **Purpose:** Receives file content from the frontend to be indexed in the Milvus vector database.
-   **Request Body:**
    ```json
    [
      {
        "filePath": "src/main/java/com/example/UserDAO.java",
        "fileContent": "public class UserDAO { ... }"
      }
    ]
    ```
-   **Success Response (`202 Accepted`):**
    ```json
    {
      "status": "Indexing started",
      "fileCount": 1
    }
    ```

#### `POST /api/chat`
-   **Purpose:** Handles a new user message, orchestrates the RAG pipeline, and returns the agent's response.
-   **Request Body:**
    ```json
    {
      "conversationId": "convo_12345",
      "message": "How does the UserDAO class handle database connections?"
    }
    ```
-   **Success Response (`200 OK`):**
    ```json
    {
      "reply": "The UserDAO class uses a direct JDBC connection. It is recommended to refactor this to use a try-with-resources statement for better resource management.",
      "sources": [
        "src/main/java/com/example/UserDAO.java"
      ]
    }
    ```

---

### 3. Agent Logic & Workflow

The `AgentService` is the central orchestrator. It manages the two primary workflows: Indexing and Chat.

#### Indexing Workflow (`/api/index`)
1.  **Receive Files:** The service accepts a list of files from the controller.
2.  **Chunking:** Each file's content is passed to a `CodeChunker` utility, which splits the code into smaller, logical segments (e.g., by method or class).
3.  **Embedding:** Each chunk is sent to an embedding model via LangChain4j.
4.  **Storage:** The resulting vector embeddings, along with their source code and file path metadata, are persisted to the **Milvus** `code_chunks` collection.

#### RAG Workflow (`/api/chat`)
1.  **Receive Query:** The user's message is passed to the `AgentService`.
2.  **Embed Query:** The message is converted into a vector embedding.
3.  **Search:** The agent uses the `MilvusSearchTool` to find the most relevant code chunks in Milvus.
4.  **Construct Prompt:** A detailed prompt is constructed for the LLM, containing the original user query and the retrieved code chunks as context.
5.  **Generate Response:** The prompt is sent to the configured LLM.
6.  **Return Answer:** The LLM's generated response is sent back to the frontend.

---

### 4. Tool Library

The agent's capabilities are defined by its available tools, which are injected as beans into the `AgentService`.

#### Phase 1 Tools (Read-Only)
-   **`MilvusSearchTool`**:
    -   *Input:* A natural language query (string).
    -   *Action:* Embeds the query and performs a similarity search against the Milvus `code_chunks` collection.
    -   *Output:* A list of the most relevant `source_code` snippets (string).
-   **`FileReadTool`**:
    -   *Input:* A file path (string).
    -   *Action:* Reads the full, original content of a file from the user's project (Note: Requires a mechanism to access the files indexed in the session).
    -   *Output:* The file's content (string).

#### Phase 3 Tools (Read-Write)
-   **`WriteFileTool`**:
    -   *Input:* A file path and new content (strings).
    -   *Action:* Overwrites the target file. **Requires user approval from the frontend before execution.**
    -   *Output:* A status message (e.g., "Successfully wrote to file.java").

---

### 5. Configuration (`application.yml`)

The backend requires configuration to connect to external services.

```yaml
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