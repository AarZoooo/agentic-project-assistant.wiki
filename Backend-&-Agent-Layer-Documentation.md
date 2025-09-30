# Backend & Agent Layer Documentation

This document describes the architecture and logic of the backend server, which acts as the "brain" of the application. It is a monolithic Spring Boot application responsible for handling API requests, orchestrating the agent's actions, and communicating with the data layer.

---

### 1. Architecture

The backend is built using **Java 21+** and **Spring Boot 3**. This single application exposes a REST API for the frontend and contains all the core agentic logic, powered by the **LangChain4j** library. This unified approach simplifies development and deployment.

The standard Spring Boot project structure is used:
-   `controller/`: For API endpoints.
-   `service/`: For business logic, including the main `AgentService`.
-   `dto/`: Data Transfer Objects for API requests and responses.
-   `tools/`: Self-contained classes that represent agent tools.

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

### 3. Agent Logic (RAG Workflow)

For each incoming chat message, the `AgentService` executes a Retrieval-Augmented Generation (RAG) workflow:

1.  **Receive Query:** The user's message is received from the `/api/chat` endpoint.
2.  **Embed Query:** The message is converted into a vector embedding.
3.  **Search:** The agent uses the `MilvusSearchTool` to query the `code_chunks` collection in Milvus, retrieving the most semantically similar code snippets.
4.  **Construct Prompt:** A detailed prompt is constructed for the LLM, containing the original user query and the retrieved code chunks as context.
5.  **Generate Response:** The prompt is sent to the configured Large Language Model (e.g., GPT-4, Gemini).
6.  **Return Answer:** The LLM's generated response is sent back to the frontend.

---

### 4. Tool Library

The agent's capabilities are defined by its available tools.

#### Phase 1 Tools (Read-Only)
-   `MilvusSearchTool`: Takes a user query, embeds it, and searches Milvus for relevant code chunks.
-   `FileReadTool`: Reads the content of a specific file from the indexed project.

#### Phase 3 Tools (Read-Write)
-   `WriteFileTool`: Takes a file path and new content, and overwrites the existing file.
-   `CreateFileTool`: Creates a new file at a specified path with given content.
-   `DeleteFileTool`: Deletes a file at a specified path.