# Data Layer Documentation

This document outlines the database architecture for the agentic project assistant. The application uses a two-database approach to manage its memory: a document database for conversational history and a vector database for semantic knowledge.

---

### 1. MongoDB: Conversational Memory

MongoDB is used to store the history of interactions between the user and the agent. This allows the application to be stateful and reference past messages.

-   **Database:** `agent_db`
-   **Collection:** `conversations`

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