# AgentFlowEngine

**An integrated suite for managing streaming agent conversations, state encoding, and responsive user interface components.**

AgentFlowEngine is a comprehensive framework designed to manage the entire lifecycle of interactive agent conversations. It provides the necessary mechanisms for state management, real-time streaming of agent responses, robust database operations, and user-friendly interface components required to build responsive applications around streaming AI agents.

## ✨ Features

*   **Streaming Conversation Management:** Handles the real-time flow and streaming of chat messages for seamless user experience.
*   **State Encoding:** Provides modules for efficient encoding and tracking of conversation states, ensuring agents operate in a predictable manner.
*   **Agent Request Orchestration:** Defines the structure for agents to request actions and manage workflow execution.
*   **Integrated UI Components:** A collection of modular and responsive UI components (Svelte, TypeScript) designed for displaying conversation status, modal dialogues, and detailed feedback.
*   **Database Interaction:** Dedicated modules for persistent storage, managing agent state, and history retrieval.
*   **Robust Testing Infrastructure:** Comprehensive test scripts ensure the reliability and correctness of state transitions, network services, and core logic.

## 🚀 Architecture & Core Modules

AgentFlowEngine is structured around coupling state management, real-time networking, database operations, and front-end display into a cohesive system.

### Conversational Core
Manages the flow and persistence of interactions:
*   `src/state_encoding.ts`: Handles the encoding and decoding of complex conversational states.
*   `src/conversation_messages.ts`: Tracks the history and structure of all messages within a session.
*   `src/agent_request.ts`: Defines the formal mechanism for agents to request actions or workflow steps.

### Networking & Streaming
Facilitates real-time communication between the agent backend and the user interface:
*   `src/network/streaming_mock_chatml_fetcher.ts`: Handles streaming logic for fetching chat data.
*   `src/network/broadcast_service.ts`: Manages the service layer for broadcasting real-time updates.

### Data Persistence
Ensures all critical operational state is reliably stored:
*   `src/db/database_operations.ts`: General functions for database read and write operations.
*   `src/db/fleet_pending_action_store.ts`: Specific store for handling agent actions that are pending completion.

### User Interface (UI)
Provides responsive and intuitive components for the user to monitor and interact with the agent process:
*   `src/ui/*`: Includes components such as modals, dialog components, status items, and tooltips, facilitating context-aware display of information.

## ⚙️ Setup and Configuration

### Prerequisites
*   Node.js environment
*   npm or yarn

### Installation
Clone the repository and install dependencies:

```bash
git clone https://github.com/sharmapatel121/AgentFlowEngine.git
cd AgentFlowEngine
npm install
```

### Configuration
The system relies on configuration files to define execution flows and build environment specific settings:
*   `cef_build.yaml`: Configuration for custom build processes.
*   `nb_settings.yaml`: Settings related to environment or operation execution.
*   `test_steps.yaml`: Definition of sequence steps for test execution.

## 📚 Usage Examples (Illustrative)

While detailed examples are handled within the source code, the system is configured via the defined YAML files, setting up paths for build, scheduling, and testing:

1.  **Workflow Setup:** Utilize `test_steps.yaml` to define and execute agent interaction workflows.
2.  **Application Settings:** Adjust system behaviors and environment variables using `nb_settings.yaml`.
3.  **Build Control:** Use `cef_build.yaml` to manage the artifact creation process.