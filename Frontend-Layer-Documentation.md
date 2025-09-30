# Frontend Layer Documentation

This document describes the user-facing component of the application. The frontend is a modern, single-page application (SPA) responsible for rendering the chat interface, managing user interactions, and securely accessing the local file system.

---

### 1. Technology Stack

-   **Framework:** **React** (bootstrapped with **Vite** for a fast development experience).
-   **Language:** JavaScript (or TypeScript).
-   **Styling:** TBD (e.g., Tailwind CSS, CSS Modules).
-   **API Communication:** The native `fetch` API is used for all requests to the backend.

---

### 2. Core Challenge: Local File Access

To allow the agent to read a local codebase, the frontend must get explicit permission from the user. This is handled securely without any server-side code or plugins, using the modern **File System Access API** available in most browsers.

**Workflow:**
1.  The user clicks a button (e.g., "Select Project Directory").
2.  The browser's native directory picker is displayed.
3.  The user selects a folder and grants the application read-only permission.
4.  The frontend can then recursively read the contents of the files within that directory for the current session.

---

### 3. Component Breakdown

The UI is built from a collection of reusable React components.

-   **`DirectoryPicker.jsx`**: The initial component shown to the user. It contains the button to trigger the file system directory picker.
-   **`ChatWindow.jsx`**: The main component that orchestrates the chat interface once a directory has been selected.
-   **`MessageList.jsx`**: Renders the list of messages within the `ChatWindow`.
-   **`MessageBubble.jsx`**: A component to display a single message, styled differently for the `user` and the `assistant`.
-   **`MessageInput.jsx`**: The text input field and send button at the bottom of the chat window.
-   **`CodeBlock.jsx`**: A specialized component used to render code snippets returned by the agent, complete with syntax highlighting.

---

### 4. API Communication

All communication with the backend is handled through a centralized service module (e.g., `services/api.js`) to keep the code clean and maintainable.

-   **`startIndexing(files)`**: A function that takes an array of file objects and sends them to the `POST /api/index` endpoint.
-   **`sendMessage(conversationId, message)`**: A function that sends a new user message to the `POST /api/chat` endpoint and returns the agent's response.