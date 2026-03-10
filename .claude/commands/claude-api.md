---
description: Build apps with the Claude API or Anthropic SDK
---

Help the user build an application using the Claude API or Anthropic SDK.

## Reference Documentation

Before starting, fetch the latest official documentation using WebFetch:

1. **API overview**: https://docs.anthropic.com/en/api/getting-started
2. **Claude Agent SDK overview**: https://docs.claude.com/en/api/agent-sdk/overview
3. **Based on user's language, read the SDK reference**:
   - TypeScript/JavaScript: https://docs.claude.com/en/api/agent-sdk/typescript
   - Python: https://docs.claude.com/en/api/agent-sdk/python

**Always check for the latest package versions** before installing.

## Gather Requirements

Ask questions one at a time, waiting for a response before proceeding:

1. **Language**: "Are you using TypeScript/JavaScript or Python?"
2. **Use case**: "What would you like to build? (e.g., chatbot, coding assistant, data analysis agent)"
3. **SDK type**: "Are you using the standard Anthropic SDK (`anthropic` / `@anthropic-ai/sdk`) or the Claude Agent SDK?"
4. **Starting point**: "Would you like a minimal working example or a more complete setup with project scaffolding?"

Skip any questions already answered by the user's context or $ARGUMENTS.

## Implementation

Based on the requirements:

### Project Setup

**TypeScript:**
```bash
npm init -y
npm install @anthropic-ai/sdk@latest   # or @anthropic-ai/claude-agent-sdk@latest
```

**Python:**
```bash
pip install anthropic   # or claude-agent-sdk
```

### Key Patterns

**Standard Anthropic SDK (messages API):**
```typescript
import Anthropic from "@anthropic-ai/sdk";
const client = new Anthropic();
const message = await client.messages.create({
  model: "claude-opus-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello!" }],
});
```

**Claude Agent SDK:**
```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
const response = await query({
  prompt: "Hello!",
  options: { maxTokens: 1024 }
});
```

### Environment Setup

- Create `.env.example` with `ANTHROPIC_API_KEY=your_api_key_here`
- Add `.env` to `.gitignore`
- API keys available at https://console.anthropic.com/

## After Implementation

1. Verify the code works: run type checking (TypeScript: `npx tsc --noEmit`) or syntax validation (Python)
2. Fix all errors before considering the task complete
3. Summarize what was built and provide next steps for the user

## Important Notes

- **Default to the latest Claude model**: `claude-opus-4-6` for most capable, `claude-haiku-4-5-20251001` for speed
- **Never hardcode API keys** — always use environment variables
- **Check for latest package versions** before installing
