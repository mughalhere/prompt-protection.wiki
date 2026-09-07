# Framework Integrations

Each integration is a separate export subpath. Framework SDKs are **optional peer dependencies** — the base install stays zero-dependency.

## Express

```typescript
import express from 'express';
import { promptProtectionMiddleware } from 'prompt-protection/middleware/express';

const app = express();
app.use(express.json());

app.post('/api/chat', promptProtectionMiddleware({
  field: 'prompt',
  threshold: 45,
  flagThreshold: 25,
  onFlag: (result) => metrics.increment('prompt.flagged', { categories: result.categories }),
  onError: (err, req, res) => res.status(400).json({ error: 'Request rejected' }),
}), (req, res) => {
  // req.body.prompt has passed the scanner
});
```

Mount on the prompt route, not globally. Missing/invalid fields call `next()` and do nothing. Pass `session` or `getSession(req)` for multi-turn correlation.

## Next.js App Router

```typescript
// app/api/chat/route.ts
import { withPromptProtection } from 'prompt-protection/middleware/nextjs';
import { NextResponse } from 'next/server';

export const POST = withPromptProtection(
  async (req) => {
    const { prompt } = await req.json();
    return NextResponse.json({ reply: await callLLM(prompt) });
  },
  { field: 'prompt', threshold: 45, flagThreshold: 25 },
);
```

Returns 400 before your handler runs on a block. Works without `next` installed (falls back to a plain `Response`).

## React

```typescript
import { usePromptProtection } from 'prompt-protection/react';

function ChatInput() {
  const { verify, error, result } = usePromptProtection({ threshold: 35, enableSession: true });
  const onSend = () => {
    try { verify(input); sendToLLM(input); }
    catch { /* error state is set automatically */ }
  };
}
```

Fully offline — zero network calls. `enableSession` correlates deferred follow-ups with recently blocked turns.

## Vercel AI SDK

See [[Agentic AI and MCP]] — `promptProtectionMiddleware()` for `wrapLanguageModel`.

## AI second-opinion adapters

Chain a model classifier after the deterministic pass. The sync verdict always wins; the model may only escalate.

```typescript
import { verifyPromptAsync } from 'prompt-protection';
import { ClaudeAdapter } from 'prompt-protection/adapters/claude';   // needs @anthropic-ai/sdk
// or: import { OpenAIAdapter } from 'prompt-protection/adapters/openai';   // needs openai

await verifyPromptAsync(input, {
  adapter: new ClaudeAdapter({ apiKey: process.env.ANTHROPIC_API_KEY! }),
  fallbackToSync: true,
});
```

## Browser / edge

```html
<script type="module">
  import { verifyPrompt } from 'https://cdn.jsdelivr.net/npm/prompt-protection/dist/index.js';
  try { verifyPrompt(userInput); } catch (e) { console.error('Blocked:', e.message); }
</script>
```

No Node built-ins, no bundler required. Runs in Cloudflare Workers and other edge runtimes.

## Peer dependency matrix

| Subpath | Optional peer |
|---|---|
| `prompt-protection/middleware/express` | `express` |
| `prompt-protection/middleware/nextjs` | `next` |
| `prompt-protection/react` | `react` |
| `prompt-protection/adapters/claude` | `@anthropic-ai/sdk` |
| `prompt-protection/adapters/openai` | `openai` |
| `prompt-protection/adapters/vercel` | `ai` |
| `prompt-protection/mcp` | `@modelcontextprotocol/sdk` |
