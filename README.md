# Scene Creator - My CopilotKit + LangGraph Learning Project

An AI-powered scene generation app I built while learning [CopilotKit](https://copilotkit.ai) integration with [LangGraph](https://www.langchain.com/langgraph) and Google's Gemini models. This app lets you create characters and backgrounds with AI, then combine them into complete scenes.

## What I Built

This project demonstrates several advanced AI integration patterns:

- **CopilotKit + LangGraph** - Connected a Python LangGraph agent to a Next.js frontend
- **Bidirectional State Sync** - Real-time state sharing between UI and backend agent
- **Human-in-the-Loop** - Approve AI actions before they execute
- **Generative UI** - Live tool execution feedback in the chat interface
- **Dynamic API Keys** - Pass credentials from frontend to agent at runtime
- **AI Image Generation** - Using Gemini 3 Pro and Nano Banana (gemini-2.5-flash-image)

## Features

- **Character Creation** - Generate character images with AI-powered descriptions
- **Background Generation** - Create environments and scene settings
- **Scene Composition** - Combine characters and backgrounds into complete scenes
- **Natural Language Editing** - Modify generated images using plain English
- **Prompt Approval System** - Review and edit image prompts before generation

## Tech Stack

**Frontend:**
- Next.js 16 with React 19
- Tailwind CSS 4 (Neo-Brutalist design)
- CopilotKit 1.10.6 for AI integration

**Backend Agent:**
- Python with LangGraph 0.6.6
- Google Gemini 3 Pro Preview (text)
- Nano Banana / gemini-2.5-flash-image (images)

## Getting Started

### Prerequisites

- Node.js 18 or higher
- Python 3.10 or higher
- Google AI API Key ([get one free here](https://makersuite.google.com/app/apikey))

### Installation

1. **Clone and install dependencies:**
```bash
git clone <your-repo-url>
cd scene-creator

# Install frontend dependencies
npm install

# Install Python agent dependencies
cd agent
pip install -r requirements.txt
cd ..
```

2. **Configure your API key:**
```bash
# Create .env file in agent directory
echo 'GOOGLE_API_KEY=your-api-key-here' > agent/.env
```

3. **Start the application:**
```bash
# This runs both frontend and backend
npm run dev
```

The app will open at [http://localhost:3000](http://localhost:3000)

## Project Structure

```
scene-creator/
├── src/                          # Frontend (Next.js)
│   ├── app/
│   │   ├── page.tsx             # Main UI with CopilotKit
│   │   ├── layout.tsx           # App layout & CopilotKit provider
│   │   └── api/copilotkit/      # CopilotKit API route
│   ├── components/
│   │   ├── ArtifactPanel.tsx    # Display generated artifacts
│   │   ├── ApiKeyInput.tsx      # API key management
│   │   └── CustomChatInput.tsx  # Custom chat interface
│   └── lib/
│       ├── types.ts             # TypeScript type definitions
│       └── chat-input-context.tsx
│
├── agent/                        # Backend (Python + LangGraph)
│   ├── agent.py                 # LangGraph agent with tools
│   ├── server.py                # Custom FastAPI routes
│   ├── langgraph.json           # LangGraph configuration
│   └── requirements.txt         # Python dependencies
│
└── package.json                 # Project scripts
```

## How It Works

### 1. Shared State Pattern

The frontend and backend share state bidirectionally through CopilotKit:

**Frontend** (`src/app/page.tsx`):
```typescript
const { state, setState } = useCoAgent<AgentState>({
  name: "sample_agent",
  initialState: {
    characters: [],
    backgrounds: [],
    scenes: [],
    apiKey: ""
  },
});

// Update state from UI
setState((prev) => ({ ...prev, apiKey: newKey }));
```

**Backend Agent** (`agent/agent.py`):
```python
class AgentState(MessagesState):
    characters: List[dict] = []
    backgrounds: List[dict] = []
    scenes: List[dict] = []
    apiKey: str = ""

# Access state in tools
api_key = state.get("apiKey", "")
```

### 2. Human-in-the-Loop Approvals

Before generating any image, the AI asks for approval:

```typescript
useHumanInTheLoop({
  name: "approve_image_prompt",
  render: ({ args, respond }) => (
    <PromptApprovalCard
      prompt={args.prompt}
      onApprove={(edited) => respond({ approved: true, prompt: edited })}
      onCancel={() => respond({ approved: false })}
    />
  ),
});
```

### 3. LangGraph Agent Tools

The agent has 6 tools for creating and editing artifacts:

```python
@tool
async def create_character(
    name: str,
    description: str,
    prompt: str,
    state: Annotated[dict, InjectedState]
) -> dict:
    """Create a new character with AI-generated image."""
    api_key = state.get("apiKey", "")
    image_url = await generate_image(prompt, api_key=api_key)
    
    return {
        "id": str(uuid.uuid4()),
        "name": name,
        "description": description,
        "imageUrl": image_url,
        "prompt": prompt
    }
```

### 4. Generative UI

Real-time feedback as tools execute:

```typescript
useCopilotAction({
  name: "create_character",
  render: ({ status, args, result }) => (
    <ToolCard
      icon="👤"
      title="Creating Character"
      status={status}
      description={args?.description}
      result={result ? `Created "${result.name}"` : undefined}
    />
  ),
});
```

## Development Commands

```bash
# Start both frontend and backend
npm run dev

# Start frontend only
npm run dev:ui

# Start backend only (from agent directory)
cd agent
langgraph dev

# Build for production
npm run build
```

## Troubleshooting

### Backend Not Connecting

If you see `ECONNREFUSED` errors:

1. **Check if backend is running:**
   ```bash
   lsof -i :8123
   ```

2. **Verify LangGraph server started:**
   ```bash
   cd agent
   langgraph dev
   # Should show: API: http://127.0.0.1:8123
   ```

3. **Check environment variables:**
   ```bash
   cat agent/.env
   # Should have: GOOGLE_API_KEY=your-key
   ```

### Images Not Generating

Make sure your Google API key:
- Is valid and active
- Has Gemini API access enabled
- Is correctly set in the agent `.env` file OR entered in the UI

## What I Learned

This project taught me:

- How to integrate LangGraph agents with modern React applications
- Implementing bidirectional state synchronization patterns
- Building human-in-the-loop AI workflows
- Working with generative UI patterns
- Managing dynamic credentials in multi-tier applications
- Deploying Python agents alongside Next.js frontends

## Resources

- [CopilotKit Documentation](https://docs.copilotkit.ai)
- [LangGraph + CopilotKit Guide](https://docs.copilotkit.ai/coagents/langgraph/langgraph-native-python)
- [Google Gemini API Docs](https://ai.google.dev/docs)
