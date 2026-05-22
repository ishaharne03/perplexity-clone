# Perplexity Clone using LangGraph and OpenAI

A lightweight AI powered research assistant inspired by Perplexity AI, built with LangGraph, OpenAI APIs, and DuckDuckGo search.

This project demonstrates how to build a multi step conversational search and reasoning system that:

- Understands user queries
- Asks clarification questions when needed
- Generates intelligent search queries
- Searches the web
- Scrapes webpages
- Summarizes findings
- Produces a final cited response
- Maintains conversation memory across interactions

The notebook is designed as an educational end to end implementation of an AI research workflow using graph based orchestration.

---

# Features

## Intelligent Clarification System

The assistant first analyzes whether the user query is ambiguous.

Example:

```text
User: Champions Trophy 2025 Match
```

Instead of hallucinating, the system may ask:

```text
Are you referring to the recent cricket match between Australia and Afghanistan?
```

This creates a much more reliable search experience.

---

## Multi Step AI Workflow using LangGraph

The project uses a graph based pipeline where every node performs a specific task.

### Workflow

```text
User Query
   ↓
Additional Questions
   ↓
Ask User (if needed)
   ↓
Generate Search Queries
   ↓
DuckDuckGo Search
   ↓
Web Scraping
   ↓
Summarization
   ↓
Final AI Response
```

---

## Web Search Integration

Uses DuckDuckGo Search to fetch relevant search results without requiring paid APIs.

---

## Web Scraping

Extracts webpage content from search results for deeper contextual understanding.

---

## Memory Support

Implements conversational memory using:

```python
MemorySaver()
```

This allows the graph to pause, resume, and maintain conversation state.

---

## Streaming and Stateful Execution

The notebook demonstrates:

- Graph interruptions
- Paused states
- Resuming execution
- Updating graph state dynamically

This is extremely useful for building real world AI agents.

---

# Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | AI workflow orchestration |
| LangChain | LLM utilities and messaging |
| OpenAI API | LLM reasoning and generation |
| DuckDuckGo Search | Web search |
| BeautifulSoup4 | HTML parsing |
| html2text | Webpage cleaning |
| Google Colab | Development environment |

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/perplexity-clone.git
cd perplexity-clone
```

Install dependencies:

```bash
pip install -q -U langchain langgraph==0.3.2 langchain_community openai langchain_openai duckduckgo-search html2text beautifulsoup4 langgraph-prebuilt
```

---

# Environment Setup

Set your OpenAI API key.

## Google Colab

```python
from google.colab import userdata
import os

os.environ["OPENAI_API_KEY"] = userdata.get('OPENAI_API_KEY')
```

## Local Environment

```python
import os
os.environ["OPENAI_API_KEY"] = "your_api_key"
```

---

# Project Structure

## Core Components

### 1. System Prompts

Defines the behavior of the assistant including:

- Clarification logic
- Search generation behavior
- Summarization instructions
- Citation formatting

---

### 2. Search Engine Layer

Uses:

```python
DDGS()
```

to fetch search results programmatically.

---

### 3. LangGraph Nodes

The graph contains nodes such as:

```python
perplexity.add_node('Additional Questions', OverallState.additional_questions_node)
perplexity.add_node('Ask', OverallState.ask_node)
perplexity.add_node('Query Generator', OverallState.search_query_node)
perplexity.add_node('Search Results', OverallState.search_results_node)
perplexity.add_node('Web Scraper', OverallState.web_scape_node)
```

Each node handles a specific part of the reasoning pipeline.

---

### 4. Memory Management

```python
from langgraph.checkpoint.memory import MemorySaver
memory = MemorySaver()
```

Used for maintaining graph checkpoints and conversational continuity.

---

# Example Usage

## Example 1: Direct Question

```python
inputs = {
    "messages": [HumanMessage(content="Champions Trophy 2025 Match")],
}

outputs = perplexity_graph.invoke(inputs, config)
```

The graph:

1. Checks ambiguity
2. Searches the web
3. Scrapes content
4. Generates summarized answer

---

## Example 2: Clarification Flow

If clarification is needed:

```python
current_state = perplexity_graph.get_state(config)
```

User clarification:

```python
input_message = [HumanMessage(content="I am referring to the recent cricket match between Australia and Afghanistan")]
```

Resume execution:

```python
outputs = perplexity_graph.invoke(None, config)
```

---

# Graph Visualization

The notebook also visualizes the LangGraph workflow:

```python
perplexity_graph.get_graph().draw_mermaid_png()
```

This helps understand the execution flow visually.

---

# Learning Outcomes

This project is great for understanding:

- AI Agents
- LangGraph workflows
- Multi step reasoning systems
- Retrieval augmented workflows
- Stateful AI systems
- Web augmented LLM applications
- Prompt engineering
- Conversational memory systems

---

# Future Improvements

Potential upgrades:

- Streaming responses
- Vector database integration
- RAG pipelines
- Citation verification
- Better ranking algorithms
- Async scraping
- Multi agent architecture
- Frontend interface using Streamlit or Next.js
- Source credibility scoring
- Hybrid search

---

# Use Cases

- AI research assistant
- Personal search engine
- AI powered browser
- Educational AI system
- News summarizer
- Research automation tool
- Conversational knowledge assistant

---


# Author

Built by Isha Harne.

---

# License

This project is open source and available under the MIT License.
