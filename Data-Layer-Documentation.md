# Data Layer Documentation

This document specifies exactly what data is stored by the project assistant, how it is structured, and the rationale behind key design decisions. The application uses a **two-database architecture**:  

- **MongoDB** for conversational history (short-term memory).  
- **Milvus** for vector embeddings of source code (long-term semantic memory).  

---

## 1. MongoDB: Conversational Memory

MongoDB stores complete chat sessions, enabling the assistant to reference past messages.  
Each conversation is stored as **one document** in the `conversations` collection.

### Database
- **Database:** `agent_db`  
- **Collection:** `conversations`

### Schema Example

```json
{
  "_id": "convo_12345",              // Unique identifier for the conversation
  "userId": "user_abc",              // User reference
  "title": "Refactoring UserDAO",    // Optional conversation title
  "createdAt": "2025-09-30T12:00:00Z",
  "messages": [
    {
      "role": "user",                // "user" or "assistant"
      "content": "How can I refactor UserDAO.java?", // May contain text or code
      "timestamp": "2025-09-30T12:00:10Z"
    },
    {
      "role": "assistant",
      "content": "You can use a try-with-resources statement...",
      "timestamp": "2025-09-30T12:00:15Z"
    }
  ],

  // Optional (commented for now, can be enabled later)
  // "model": "gpt-5",
  // "tokensUsed": 245,
  // "latencyMs": 1200
}
```

### Notes
- **One doc per conversation** simplifies retrieval.  
- `messages.content` supports free text and inline code snippets.  
- Metadata fields (`model`, `tokensUsed`, etc.) are optional placeholders for future analytics.  

---

## 2. Milvus: Codebase Knowledge (RAG)

Milvus stores **vector embeddings** of source code. Each chunk of code is stored separately with metadata so the assistant can locate and reason about specific parts of a file.  

### Collection
- **Collection:** `code_chunks`

### Schema

| Field Name    | Type            | Description                                                                 |
| :------------ | :-------------- | :-------------------------------------------------------------------------- |
| `chunk_id`    | `INT64`         | Primary key. Unique ID for the code chunk.                                  |
| `file_path`   | `VARCHAR(512)`  | Relative path of the file in the project.                                   |
| `file_hash`   | `VARCHAR(64)`   | SHA-256 hash of the entire file at the time of embedding. Detects changes.  |
| `start_line`  | `INT`           | First line number of this chunk in the file.                                |
| `end_line`    | `INT`           | Last line number of this chunk in the file.                                 |
| `source_code` | `VARCHAR(4096)` | Raw text of the chunk.                                                      |
| `embedding`   | `FloatVector`   | Vector embedding representing the semantic meaning of `source_code`.        |

### Indexing Configuration
- **Index Type:** `IVF_FLAT`  
- **Metric Type:** `L2` (Euclidean distance)  
- **nlist:** `1024`  

### Chunking Strategy
- Fixed-size chunks (e.g., ~512–1024 tokens).  
- Overlap of 10–20% between adjacent chunks to preserve context continuity.  
- Chunks can be re-embedded selectively using `file_hash` + `start_line`/`end_line` if a file changes.  

---

## 3. Design Rationale

1. **MongoDB for Conversations**  
   - Flexible schema for chat history.  
   - Efficient retrieval by `_id`.  
   - Storing all messages in one document keeps session context atomic.  

2. **Milvus for Embeddings**  
   - Designed for vector similarity search.  
   - Metadata (path, lines, hash) allows traceability and selective updates.  
   - Fixed-size chunks make retrieval more uniform and predictable.  

3. **File Hashes**  
   - Prevent stale embeddings when files are edited.  
   - Enable efficient “diff and re-embed” workflows later.  

4. **No Cross-Linking (for now)**  
   - Conversations and embeddings are independent.  
   - Future enhancement: store references to `chunk_id` used in answers for traceability.  

---
