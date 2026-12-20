# Agentic Workflow Examples with LLMs

This repository is a curated collection of advanced examples demonstrating how to build complex, multi-agent, and agentic workflows using Large Language Models (LLMs) in Python. The goal is to move beyond simple API calls and model how LLMs can orchestrate multi-step reasoning and complex tasks using state machines and graph patterns.

## 🚀 Project Overview

This project leverages modern LLM orchestration frameworks (primarily **LangGraph** and **LangChain**) to implement advanced architectural patterns, including:

*   **Sequential Calling:** Executing steps in a strict, defined order.
*   **Parallel Processing:** Running multiple independent steps concurrently using a shared state.
*   **Chaining & Graphs:** Defining complex state transitions and looping structures (cycles) to achieve sophisticated, iterative reasoning.

### 🛠️ Core Technologies

*   **LangGraph:** Used for defining stateful, cyclic graphs, allowing the LLM agents to pass state between nodes and potentially loop until a condition is met.
*   **LangChain:** Provides the underlying components for LLM integration, chain management, and tool use.
*   **OpenAI/LLM Studio:** Demonstrates connectivity to various LLM endpoints (OpenAI or local models via LLM Studio API).
*   **Python:** The core language for implementing the workflows.

## 📂 Project Structure

The project is organized into distinct directories, each demonstrating a specific workflow pattern:

### `Agentic_LLM_workflow's/Sequential_LLM_Calling`
Demonstrates simple, linear workflows where the output of one LLM call directly serves as the input for the next. Ideal for tasks that must be completed in a fixed order (e.g., drafting $\rightarrow$ reviewing $\rightarrow$ formatting).

### `Agentic_LLM_workflow's/Prompt_chaining_example`
Showcases the use of a `StateGraph` (LangGraph). This example defines a structured state (`State(input: str, output: str)`) and implements a dedicated node (`call_llm`) that updates the shared state, demonstrating the core concepts of graph-based state management.

### `Agentic_LLM_workflow's/Parallel_workflow_examples`
Illustrates how to handle workflows that require multiple, independent components to contribute to a single final state. This is crucial for tasks like comprehensive analysis or scoring, where multiple metrics must be gathered concurrently.

### `Agentic_LLM_workflow's/Circular_Blog_generation_and_Posting`
A more advanced example that models a cyclical, agentic process (like content generation and iteration). These workflows often involve feedback loops, allowing the LLM to refine its output based on intermediate results until a satisfactory state is reached.

## ⚙️ Setup and Usage

### Prerequisites
1.  Python 3.12+
2.  An API Key for your chosen LLM provider (e.g., OpenAI or a local endpoint via LLM Studio).

### Installation
Install the necessary dependencies defined in `pyproject.toml`:

```bash
pip install -r pyproject.toml
```

### Environment Variables
Create a `.env` file in the project root (`D:\Projects\Agentic_workflows`) and populate it with your API credentials.

Example for OpenAI:
```env
# If using OpenAI
OPENAI_API_KEY="sk-..."

# If using local LLM Studio API (as demonstrated in examples)
LM_STUDIO_API="http://127.0.0.1:1234/v1"
# Note: The specific environment variable needed depends on the example you run.
```

### Running Examples
Navigate to the specific folder (e.g., `Agentic_LLM_workflow's/Prompt_chaining_example`) and execute the corresponding Jupyter Notebook (`.ipynb`) to run the workflow demonstration.

## 💡 Key Concepts Explained

*   **State Management:** The core of these workflows is maintaining a consistent `State` object that passes data between nodes and functions.
*   **Nodes:** Individual functions or steps within the graph that perform a specific action (e.g., calling the LLM).
*   **Edges:** The directed connections between nodes that dictate the flow of execution.
*   **Agentic Loop:** The ability for the workflow to execute a step, check the output, and decide whether to repeat the process or terminate, enabling complex, self-correcting behavior.