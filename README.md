# n8n AI Workflows

A collection of seven [n8n](https://n8n.io) workflows exploring AI agents, retrieval-augmented generation (RAG), the Model Context Protocol (MCP) and multi-agent pipelines, built mainly with Google Gemini.

## Workflows

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| RAG ingestion | [`agentic_RAG.json`](agentic_RAG.json) | Form | Embeds submitted text into an in-memory vector store |
| RAG retrieval | [`RAG_retrieve.json`](RAG_retrieve.json) | Chat | College handbook assistant that answers from the vector store |
| Student research assistant | [`stu-ass-chat.json`](stu-ass-chat.json) | Chat | Researches questions using Wikipedia |
| GitHub assistant | [`github_mcp_demo.json`](github_mcp_demo.json) | Chat | Works with GitHub through GitHub's MCP server |
| Food ordering assistant | [`mcp_demo.json`](mcp_demo.json) | Chat | Zomato ordering agent (MCP endpoint needs fixing, see below) |
| Calculator MCP server | [`calculator-mcp.json`](calculator-mcp.json) | MCP Server | Exposes a calculator tool to MCP clients |
| Multi-agent content pipeline | [`Multi-Agent_Content_Pipeline.json`](Multi-Agent_Content_Pipeline.json) | Chat | Five agents research, write, critique, edit and summarise an article |

## Getting started

### Prerequisites

- An n8n instance (cloud or self-hosted) recent enough to include the AI Agent and MCP nodes
- A Google Gemini API key
- A GitHub personal access token (for the GitHub assistant)
- A Zomato account (for the food ordering assistant)

### Import a workflow

1. Clone or download this repository.
2. In n8n, create a new workflow.
3. Open the **⋯** menu, choose **Import from File**, and select a `.json` file.
4. Reconnect the credentials on each node that needs them.
5. Save, then test from the editor. Activate the workflow to use its production URL.

### Credentials

| Credential type in n8n | Used by |
|---|---|
| Google Gemini (PaLM) API | All workflows except the calculator MCP server |
| Bearer Auth (GitHub token) | `github_mcp_demo` |
| MCP OAuth2 | `mcp_demo` |

Give the GitHub token only the permissions you need.

## Workflow details

### 1. RAG: ingestion and retrieval

These two workflows work as a pair. Both use the memory key `vector_store_key`.

```mermaid
flowchart LR
    A[Form input] --> B[Vector Store: insert]
    C[Data Loader] --> B
    D[Gemini Embeddings] --> B
    B -. shared memory key .-> E[Vector Store: retrieve as tool]
    F[Chat] --> G[AI Agent]
    E --> G
```

**Usage**

1. Run `agentic_RAG`, open the form, and paste your handbook text into the **upload txt** field. This is a text field, not a file upload.
2. Open the chat in `RAG_retrieve` and ask a question, for example about an attendance or eligibility rule in your document.

The assistant is instructed not to invent policies and to say when the handbook has no answer.

The vector store lives in n8n's memory, so its contents are lost when n8n restarts. Submitting the same text twice stores it twice.

### 2. Student research assistant

An agent (Gemini 3.5 Flash-Lite, with conversation memory) that has two tools:

- **Wikipedia** for general lookups
- **HTTP Request** to the Wikipedia page summary API

It gives structured answers with headings and examples, and says when information is incomplete.

Example: *"Explain how transformers work in simple language."*

### 3. GitHub assistant

An agent with memory, connected to `https://api.githubcopilot.com/mcp/` using a bearer token. It can search repositories and read files, issues and pull requests.

Example: *"List the open issues in owner/repo."*

The system prompt asks the agent to confirm before creating or changing anything. This is an instruction to the model, not an enforced safeguard, so the token's permissions are the real limit.

### 4. Food ordering assistant

An agent with memory that searches restaurants, views menus and helps with orders, confirming before it places or changes one.

**Setup required:** the `zomato_mcp` node currently points to the GitHub MCP URL. Change its endpoint to:

```
https://mcp-server.zomato.com/mcp
```

Then connect an MCP OAuth2 credential. Zomato allows only approved OAuth redirect URIs, so sign-in from your n8n instance may be rejected unless Zomato enables it. See [Zomato's MCP repository](https://github.com/Zomato/mcp-server-manifest).

### 5. Calculator MCP server

Publishes n8n's Calculator tool through an MCP Server Trigger. After activation, point any MCP client at:

```
https://<your-n8n-host>/mcp/calculator-info
```

The export has no authentication configured. Add it on the trigger node before exposing the server publicly.

### 6. Multi-agent content pipeline

```mermaid
flowchart LR
    A[Chat] --> B[Set Topic] --> C[Researcher] --> D[Writer] --> E[Critic] --> F[Editor] --> G[Summarizer]
```

| Agent | Role | Tools |
|---|---|---|
| Researcher | Bullet-point research notes | Wikipedia, Think |
| Writer | First draft of about 300 words | Think |
| Critic | Five main weaknesses with fixes | Calculator, Think |
| Editor | Rewrites the draft using the critique | Think |
| Summarizer | Headline and 3-bullet summary | Think |

**Current behaviour**

- The topic is fixed in **Set Topic** as *"The impact of AI agents on small businesses"*. The chat message only starts the run. To use your message as the topic, set the field's value to the expression `{{ $json.chatInput }}`.
- The chat reply is the Summarizer's output. To read the full article, open the **Editor Agent** output in the execution view.
- One run makes several Gemini calls, so watch your API rate limits.

## Security notes

- The exported files contain credential names and IDs, not API keys or tokens.
- Never commit keys or tokens. Check any new export before pushing it.
