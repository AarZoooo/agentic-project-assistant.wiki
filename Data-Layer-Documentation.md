# Data Layer Documentation

This document outlines the database architecture for the agentic project assistant. The application uses a two-database approach to manage its memory: a document database for conversational history and a vector database for semantic knowledge.

---

### 1. MongoDB: Conversational Memory

MongoDB is used to store the history of interactions between the user and the agent. This allows the application to be stateful and reference past messages.

- **Database:** `agent_db`
- **Collection:** `conversations`

#### Schema: `conversations` Collection

Each document represents a single, complete chat session.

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

Milvus is a vector database used to store embeddings of the user's source code. This enables the Retrieval-Augmented Generation (RAG) functionality, allowing the agent to find the most relevant code snippets to answer a query.

- Collection: `code_chunks`

#### Schema: `code_chunks` Collection

Each entry represents a small, indexed piece of a source code file.

Field Name | Data Type | Description
-- | -- | --
chunk_id | INT64 | Primary Key. A unique ID for each code chunk.
file_path | VARCHAR(512) | The relative path of the source file.
source_code | VARCHAR(4096) | The raw text of the code chunk itself for context.
embedding | FloatVector | The vector embedding of the source_code.
