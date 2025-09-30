# Frontend Layer Documentation

This document describes the user-facing component of the application. The frontend is a modern, single-page application (SPA) responsible for rendering the chat interface, managing user interactions, and securely accessing the local file system.

---

### 1. Technology Stack

-   **Framework:** **React** (bootstrapped with **Vite** for a fast development experience).
-   **Language:** JavaScript (or TypeScript).
-   **Styling:** **Tailwind CSS** for a utility-first approach to styling, enabling rapid UI development.
-   **Syntax Highlighting:** **`react-syntax-highlighter`** for rendering code blocks returned by the agent.
-   **API Communication:** The native `fetch` API, wrapped in a dedicated service module.

---

### 2. Core Challenge: Local File Access

To allow the agent to read a local codebase, the frontend must get explicit permission from the user. This is handled securely using the modern **File System Access API**.

**Workflow:**
1.  The user clicks a button (e.g., "Select Project Directory").
2.  The browser's native directory picker is displayed.
3.  The user selects a folder and grants read-only permission.
4.  The frontend then recursively reads the contents of the files (e.g., filtering for `.java`, `.py`, `.md`).
5.  This file data (`{filePath, fileContent}`) is sent in a single batch to the backend's `/api/index` endpoint.
6.  Upon a successful response, the UI transitions from the directory picker view to the main chat interface.

---

### 3. State Management

For simplicity, the application will start with React's native state management hooks (`useState`, `useContext`).

-   **`AppContext`**: A global context can be used to hold the session state, such as the current `conversationId` and the list of messages, to avoid prop-drilling.

---

### 4. Component Breakdown

The UI is built from a collection of reusable React components.

-   **`DirectoryPicker.jsx`**:
    -   *State:* `isLoading` (to show a spinner while files are being indexed).
    -   *Responsibility:* Handles the logic for the File System Access API and calls the `api.startIndexing` service.
-   **`ChatWindow.jsx`**:
    -   *State:* `messages` (an array of message objects), `isLoading` (for when the agent is replying).
    -   *Responsibility:* The main container. Fetches and displays the conversation history and orchestrates child components.
-   **`MessageBubble.jsx`**:
    -   *Props:* `message` (an object containing the role and content).
    -   *Responsibility:* Displays a single message, styled differently for the `user` and the `assistant`.
-   **`MessageInput.jsx`**:
    -   *State:* `inputValue`.
    -   *Responsibility:* Manages the text input and calls the `api.sendMessage` service on form submission.
-   **`CodeBlock.jsx`**:
    -   *Props:* `codeString`, `language`.
    -   *Responsibility:* Uses `react-syntax-highlighter` to render formatted code snippets.

---

### 5. API Communication (`services/api.js`)

All communication with the backend is handled through a centralized service module to keep the code organized.

-   **`startIndexing(files)`**:
    -   *Action:* Takes an array of file objects, sends them to `POST /api/index`.
    -   *Returns:* A promise that resolves with the server's confirmation.
-   **`sendMessage(conversationId, message)`**:
    -   *Action:* Sends a new message to `POST /api/chat`.
    -   *Returns:* A promise that resolves with the agent's full response object, including `reply` and `sources`.