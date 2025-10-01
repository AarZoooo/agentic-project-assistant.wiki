# Project Overview

### Project Vision
An AI-powered coding assistant that enables conversational Q&A and refactoring on a local codebase through a web interface. The goal is to provide developers with an intelligent pair-programmer that improves velocity and code quality.  

### Core Problem
Developers lose time understanding legacy codebases, debugging complex logic, and performing repetitive refactoring tasks. This project aims to reduce that overhead by automating comprehension and code modification in a controlled, review-first workflow.  

---

### Key Features

#### Phase 1: Code Comprehension (User-Facing)
-   Select a local project directory for secure indexing (note: code is transferred to the backend server for embedding).  
-   Ask natural language questions such as *“How is user authentication handled?”* and receive context-aware answers synthesized from the relevant files.  
-   Request detailed explanations of specific functions or classes, including purpose, parameters, and return values.  

#### Phase 2: Reproducible Environment (Developer-Facing)
-   Launch the complete application stack—frontend, backend, and databases—via a single `docker-compose up`.  
-   Work without needing to install or configure databases locally.  

#### Phase 3: Code Modification (User-Facing)
-   Request automated refactoring tasks (e.g., *“Refactor this class to use the Builder pattern”*).  
-   Review proposed changes in a clear diff format within the UI.  
-   Approve or reject modifications before the agent writes to local files.  

---

### Tech Stack Summary
-   **Frontend:** React (with Vite), using the File System Access API.  
-   **Backend:** Java 21+ with Spring Boot 3.  
-   **Agent Logic:** LangChain4j, chosen for Java compatibility and orchestration of retrieval-augmented generation (RAG).  
-   **Databases:**  
    - **Milvus** for vector storage (semantic context retrieval).  
    - **MongoDB** for storing conversation history.  
-   **Containerization:** Docker & docker-compose.  

---

### Development Roadmap
-   **Phase 1: Build Core Application (Read-Only MVP)**  
    - Index a local codebase.  
    - Provide conversational Q&A.  
-   **Phase 2: Containerize the Application (Docker)**  
    - Package frontend, backend, and databases into a reproducible `docker-compose` setup.  
-   **Phase 3: Implement Read-Write Agent**  
    - Add refactoring capabilities.  
    - Integrate human-in-the-loop approval workflow for code modifications.  

---

### Project Status
Early stage. Currently under development.  
