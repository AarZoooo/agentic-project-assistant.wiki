# Data Layer Documentation

This document outlines the database architecture for the agentic project assistant. The application uses a two-database approach to manage its memory: a document database for conversational history and a vector database for semantic knowledge.

---

### 1. MongoDB: Conversational Memory

MongoDB serves as the agent's **short-term, conversational memory**. It is used to store the history of interactions, allowing the application to be stateful and reference past messages within a single session.

-   **Database:** `agent_db`
-   **Collection:** `conversations`
-   **Implementation:** The Spring Boot application will interact with this collection via a `ConversationRepository` interface extending `MongoRepository`.

#### Schema: `conversations` Collection

Each document represents a single, complete chat session. Storing the entire conversation in one document is efficient for retrieval.

```json
{
  "_id": "convo_12345",
  "userId": "user_abc", 
  "createdAt": "2025-09-30T12:00:00Z",
  "title": "Refactoring UserDAO",
  "messages": [
    {
      "role": "user",
      "content": "How can I refactor UserDAO.java?",
      "timestamp": "2025-09-30T12:00:10Z"
    },
    {
      "role": "assistant",
      "content": "You can use a try-with-resources statement...",
      "timestamp": "2025-09-30T12:00:15Z"
    }
  ]
}
```

---

### 2. Milvus: Codebase Knowledge (RAG)

Milvus serves as the agent's **long-term, semantic memory**. It stores vector embeddings of the user's source code, enabling the Retrieval-Augmented Generation (RAG) functionality. This allows the agent to find the most relevant code snippets to answer a query, even if the keywords don't match exactly.

-   **Collection:** `code_chunks`

#### Schema: `code_chunks` Collection

Each entry represents a small, indexed piece of a source code file.

| Field Name  | Data Type       | Description                                              |
| :---------- | :-------------- | :------------------------------------------------------- |
| `chunk_id`  | `INT64`         | **Primary Key**. A unique ID for each code chunk.        |
| `file_path` | `VARCHAR(512)`  | The relative path of the source file for citation.       |
| `source_code` | `VARCHAR(4096)` | The raw text of the code chunk itself for context.       |
| `embedding` | `FloatVector`   | The vector embedding of the `source_code`.               |

#### Indexing Configuration

To ensure efficient similarity searches, the `embedding` field will be indexed within Milvus.

-   **Index Type:** `IVF_FLAT` (A standard, balanced index for speed and accuracy).
-   **Metric Type:** `L2` (Euclidean distance, a common choice for measuring similarity between embeddings).
-   **`nlist`:** `1024` (The number of clusters for the index).