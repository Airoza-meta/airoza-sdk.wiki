# AI Integration Examples

Airoza is designed to be AI-Agnostic, meaning you can plug in any Large Language Model (LLM) to drive intelligent, human-like interactions. Below are examples of how to integrate Airoza with popular AI platforms.

## 🤖 Supported Platforms

### OpenAI (ChatGPT)
Best for general conversation and creative comments.
*   **Example Script**: `examples/airoza_ai_agent.ts`
*   **Use Case**: Generating unique comments for target posts.

### Google Gemini
Highly efficient and integrates well with Google ecosystem.
*   **Example Script**: `examples/airoza_google_gemini.ts`
*   **Use Case**: Context-aware engagement using Gemini Pro.

### Anthropic Claude
Known for high-quality, nuanced, and safe human-like responses.
*   **Example Script**: `examples/airoza_anthropic_claude.ts`
*   **Use Case**: Managing deep conversation threads and sophisticated sub-comments.

---

## 🛠️ Advanced Automation Patterns

### Auto-Reply Agent
Automates the process of replying to incoming comments on your posts. 
*   **Script**: `examples/airoza_auto_reply.ts`
*   **Logic**: 
    1. Monitor post comments via `GET /api/comments/:mediaId`.
    2. Pass comment text to AI model.
    3. Post the AI-generated reply using `POST /api/comment` with `replyToId`.

### Thread Engagement (Sub-Comments)
Engage with discussions happening within comment threads.
*   **Script**: `examples/airoza_sub_comment_agent.ts`
*   **Logic**: Detects multi-level comment chains and uses AI to participate in the conversation at the sub-comment level.

---

## 🚀 Getting Started
To use these examples:
1. Ensure your Airoza server is running.
2. Install the required AI SDKs:
   ```bash
   npm install openai @google/generative-ai @anthropic-ai/sdk axios
   ```
3. Update the API keys in the example scripts.
4. Run the script using `ts-node`:
   ```bash
   npx ts-node examples/airoza_auto_reply.ts
   ```
