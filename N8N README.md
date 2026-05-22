# n8n: Workflow Automation for AI & APIs

n8n is an open-source, node-based workflow automation tool that serves as a powerful, self-hostable alternative to Zapier or Make (Integromat). It is particularly popular for building AI agents and LLM chains locally.

## Do you need the platform (n8n Cloud)?

**No, you do not need their cloud platform.** n8n is fair-code licensed, meaning you can self-host it completely for free on your own machine or server.

| Feature | Self-Hosted (Free) | n8n Cloud (Paid) |
| :--- | :--- | :--- |
| **Cost** | 100% Free | Subscription-based |
| **Data Privacy** | All data stays local (highly secure) | Hosted on n8n servers |
| **Execution Limits** | None (limited only by your hardware) | Restricted by plan tier |
| **Local AI Integration** | Connects easily to local tools (Ollama, etc.) | Requires exposing local APIs to the web |

## Core Concepts & How to Use It

1. **Nodes & Connections**: 
   Workflows are built visually by connecting boxes called **Nodes**. 
   - **Triggers**: Start a workflow (e.g., when a Webhook is called, on a Cron schedule, or when an Email is received).
   - **Actions**: Perform an operation (e.g., send a Slack message, fetch an API, or write to a database).

2. **Advanced AI Nodes (LangChain-based)**:
   n8n features native, drag-and-drop support for building LLM applications. You can assemble:
   - **AI Agents**: Autonomous agents that can decide which tools to use.
   - **Chains & LLMs**: Directly connect to models like **Ollama** (running `llama.cpp` or Mistral/Llama3 locally) or cloud providers (OpenAI, Anthropic).
   - **Vector Stores & Embeddings**: For building Retrieval-Augmented Generation (RAG) applications locally.
   - **Memory**: Add buffer memory or database-backed memory to keep chat history.


## How to Run n8n Locally

You can launch n8n locally in less than a minute using either **Docker** or **npm**.

### Option A: Using Docker (Recommended)
Docker ensures that all dependencies are isolated and runs reliably in the background.

```bash
docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
*Once running, open your browser and navigate to:* **`http://localhost:5678`**

### Option B: Using npm / Node.js
If you have Node.js installed, you can start it instantly without Docker:

```bash
npx n8n start
```
## AI Workflow Examples:

1. **Document Analysis (RAG)**: 
   - **Trigger**: Upload a PDF file. 
   - **Process**: Split the document into chunks, generate embeddings, store them in a local Vector DB (e.g., Qdrant/Chroma).
   - **AI Step**: Query the DB with a user question and use an LLM (e.g., Llama 3 via Ollama) to synthesize the answer based on the retrieved context.
   - **Output**: A detailed answer with citations from the document.
   
2. **Autonomous Email Responder**:
   - **Trigger**: New email arrives in Gmail.
   - **Process**: LLM analyzes the email intent.
   - **AI Step**: If it's a simple query, the LLM drafts a response. If it requires data, the workflow fetches data from an API, combines it with context, and generates a final reply.
   - **Output**: Drafts the email for your review or sends it automatically.
    **Step by Step Description**:
    - Use the Email node to trigger the workflow when a new email arrives.
    - Use the LLM node to analyze the email intent.
    - Use the Response node to send the answer back to the user.

3. **Content Generation Pipeline**:
   - **Trigger**: A new item is added to a Google Sheet.
   - **Process**: Extract the topic/keywords.
   - **AI Step**: Use an LLM to generate a blog post outline, then a second LLM node to write the full article based on the outline.
   - **Output**: The generated article is saved back to the Google Sheet or posted to Slack.
