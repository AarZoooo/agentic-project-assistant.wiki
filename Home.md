# Project Overview

### Project Vision
An AI-powered coding assistant that provides conversational Q&A and performs refactoring on a local codebase through a secure web interface.

### Core Problem
Developers spend significant time understanding legacy codebases, debugging complex logic, or performing repetitive refactoring tasks. This project aims to build an intelligent agent that acts as a pair programmer, automating these tasks to improve developer velocity and code quality.

---

### Key Features

#### Phase 1: Code Comprehension (User-Facing)
-   **As a developer,** I can select a local project directory so the AI can securely index its content without uploading my code to a server.
-   **As a developer,** I can ask questions in plain English (e.g., "How is user authentication handled?") and receive a context-aware answer synthesized from the relevant files.
-   **As a developer,** I can ask for an explanation of a specific function or class, and the AI will provide a summary of its purpose, parameters, and return values.

#### Phase 2: Reproducible Environment (Developer-Facing)
-   **As a developer,** I can launch the entire application stack—frontend, backend, and both databases—with a single `docker-compose up` command.
-   **As a developer,** I can work on the project without needing to manually install or configure databases on my local machine.

#### Phase 3: Code Modification (User-Facing)
-   **As a developer,** I can ask the agent to perform a specific refactoring task (e.g., "Refactor this class to use the Builder pattern").
-   **As a developer,** I can review the proposed code changes in a clear "diff" format within the UI.
-   **As a developer,** I must explicitly approve the changes with a button click before the agent is permitted to write the changes to my local files.

---

### Tech Stack Summary
-   **Frontend:** React (with Vite) using the File System Access API.
-   **Backend:** Java 21+ with Spring Boot 3.
-   **Agent Logic:** LangChain4j for orchestration and RAG.
-   **Databases:** Milvus for vector storage and MongoDB for conversation history.
-   **Containerization:** Docker & docker-compose.

---

### Development Roadmap
-   **Phase 1: Build the Core Application (Read-Only MVP)**
    -   *Goal:* A functional web app that can index a local codebase and answer questions about it.
-   **Phase 2: Containerize the Application (Docker)**
    -   *Goal:* Package the entire working application into a reproducible `docker-compose` setup.
-   **Phase 3: Evolve to the Read-Write Agent**
    -   *Goal:* Implement agentic tools for code modification with a human-in-the-loop approval workflow.