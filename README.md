# UNRAVEL — Developer Productivity & Coding Platform 🔥
## A space only for PRIME CODERS.
**Write. Execute. Analyze. Improve.**

Unravel is a browser-based C++ development and coding practice platform designed to help developers write, execute, evaluate and understand their code in one integrated environment.

It combines an online code editor, remote code execution, automated test-case evaluation, time and space complexity analysis, and persistent coding workspaces to create a streamlined developer experience.

---

## Overview

Unravel goes beyond traditional coding practice platforms by bringing essential development and code-analysis tools into a unified workspace.

Developers can write code, execute it with custom input, validate solutions against predefined test cases, analyze algorithmic complexity and revisit previous submissions without switching between multiple tools.

## Key Features

### 1. Online Code Editor & Execution
- Integrated Ace Editor for browser-based coding.
- C++ code compilation and execution.
- Dual execution architecture:
  - Local `g++` compiler during development.
  - Judge0 CE API for production execution.
- Custom standard input (stdin) support.
- Compilation error and runtime error reporting.
- Execution timeout handling.

### 2. Automated Test-Case Evaluation
- Execute solutions against predefined test cases.
- Compare actual output with expected output.
- Identify accepted solutions and incorrect submissions.
- Display individual test-case results.
- Track passed and total test cases.
- Automatically update problem completion status.

### 3. Time & Space Complexity Analyzer
- Automated, heuristic-based complexity analysis.
- Detects loop nesting and recursive function calls.
- Recognizes common complexity patterns such as:
  - O(1)
  - O(n)
  - O(log n)
  - O(n log n)
  - O(n²)
- Provides explanations alongside estimated complexity results.

*Note: Complexity analysis is based on code-pattern heuristics and is intended as an educational aid, not a formal static-analysis guarantee.*

### 4. Persistent Developer Workspace
- Save code against individual coding problems.
- Maintain submission and analysis histories.
- Retrieve previously saved workspace states.
- Store execution results and complexity reports.
- Maintain up to 50 recent submission and analysis records per problem workspace.

### 5. Structured Coding Practice
Problems are organized into three progressive difficulty tiers:

| Tier | Focus | Problems |
|---|---|---:|
| New Born | Foundational programming and logic | 15 |
| Young Blood | Intermediate algorithms and data structures | 10 |
| Master | Advanced problem-solving | 5 |

**Total: 30 coding challenges**

Additional capabilities include:
- Problem descriptions and constraints.
- Starter code.
- Sample inputs and outputs.
- Predefined test cases.
- Completion tracking and overall mastery progress.

---

## Architecture

Unravel follows a client-server architecture with a modular backend responsible for authentication, code execution, complexity analysis and workspace persistence.

```text
                    UNRAVEL
                       |
          +------------+------------+
          |                         |
       Frontend                  Backend
          |                         |
   HTML / CSS / JS              Node.js
          |                         |
      Ace Editor                Express.js
          |                         |
          +------------+------------+
                       |
              REST API Endpoints
                       |
       +---------------+----------------+
       |               |                |
   Code Execution   Code Analysis   Workspace
       |               |                |
       |           Complexity       MongoDB
       |            Analyzer       Persistence
       |
   +---+----------------+
   |                    |
Local g++          Judge0 CE API
Development        Production
```

### Backend Components

| Component | Responsibility |
|---|---|
| Express Server | HTTP server, routing and middleware |
| Authentication | User registration and login |
| Execution Engine | C++ compilation and execution |
| Judge0 Integration | Remote production code execution |
| Complexity Analyzer | Heuristic-based time and space analysis |
| Workspace Manager | Code persistence and history management |
| MongoDB | User and workspace data storage |

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Code Editor | Ace Editor |
| UI Styling | Tailwind CSS, custom CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Code Execution | C++, g++, Judge0 CE API |
| Authentication | bcryptjs |
| HTTP Requests | Axios |
| Environment Configuration | dotenv |
| APIs | RESTful APIs |

---

## Project Structure

```text
Unravel/
│
├── client/
│   ├── images/
│   │
│   └── pages/
│       ├── index.html
│       ├── about.html
│       ├── login.html
│       ├── grind.html
│       ├── know_your_code.html
│       ├── split-layout.css
│       ├── split-layout.js
│       │
│       └── grind-styles/
│           ├── grind-core.css
│           ├── grind-insights.css
│           └── grind-results.css
│
├── src/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js (LTS recommended)
- npm
- MongoDB database (local or MongoDB Atlas)
- GCC/G++ compiler for local code execution

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd Unravel
```

### 2. Install Dependencies

```bash
cd src
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the `src` directory.

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
NODE_ENV=development
```

For production deployments, configure:

```env
NODE_ENV=production
MONGODB_URI=your_mongodb_connection_string
```

Production execution uses the Judge0 CE API.

### 4. Start the Server

```bash
node server.js
```

Open the application at:

```text
http://localhost:3000
```

---

## API Endpoints

The backend exposes RESTful endpoints for the application's core operations.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/run` | Compile and execute C++ code |
| POST | `/api/analyze` | Analyze code complexity |
| GET | `/api/workspace/state` | Retrieve saved workspace state |
| POST | `/api/workspace/state/submission` | Save submission history |
| POST | `/api/workspace/state/analysis` | Save analysis history |

---

## Engineering Highlights

Some of the key engineering challenges addressed in Unravel include:

- **Execution Abstraction:** Supporting different code execution environments for development and production.
- **Asynchronous Processing:** Integrating Judge0 submissions with token-based result polling.
- **Automated Evaluation:** Running multiple test cases and validating program outputs.
- **Heuristic Code Analysis:** Identifying common algorithmic patterns to estimate computational complexity.
- **Data Persistence:** Designing MongoDB schemas for user-specific workspaces and submission histories.
- **Modular Backend Design:** Separating execution, authentication, analysis and workspace responsibilities through dedicated API routes.

## Future Improvements

Potential areas for further development include:

- More robust static analysis and complexity estimation.
- Automated unit and integration testing.
- Expanded programming language support.
- Improved execution isolation and resource limits.
- Real-time execution monitoring and performance metrics.
- AI-assisted code reviews and optimization suggestions.
- GitHub integration for repository-based coding workflows.

---

## Project Purpose

Unravel was built to make coding practice more productive and insightful by combining code execution, automated evaluation and algorithmic analysis in a single developer-focused environment.

**The goal is simple: help developers understand not only whether their code works, but also how it works and how efficiently it performs.**

---

**Built while drinking ☕ by coding geeks**
