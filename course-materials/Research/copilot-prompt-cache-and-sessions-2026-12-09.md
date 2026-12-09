# GitHub Copilot - prompt cache, cache lifetime and what carries over between sessions

Checked 2026-12-09 against the live GitHub, VS Code, Anthropic and OpenAI docs. Question from the group: what is the default cache expiration in GitHub Copilot, and is the cache shared between sessions?

## Short answer

- Copilot uses the model providers' **prompt cache** in agentic work (VS Code agent mode, Copilot CLI, Copilot SDK). The stable start of each request (system prompt, tool definitions, instructions, earlier turns) is reused if the next request starts with exactly the same tokens.
- **GitHub publishes no single TTL.** The docs say: "Caches expire after a period of inactivity. How long depends on the model and Copilot surface, and for some models it can be just a few minutes." An older version of the page said "24 hours for OpenAI models and 1 hour for most others"; the live page no longer says that, so don't rely on those numbers.
- **The cache is not shared between conversations.** A cache hit needs an identical prefix. Two sessions in the same repository can at most share the identical start (system prompt, tools, instructions) while it is still alive; your conversation never leaks into another session or another organization's requests.
- **It matters for cost.** Since June 1, 2026 Copilot bills tokens in AI Credits (1 credit = $0.01). Cached input is typically billed at **10% of the normal input price**; cache writes are billed separately for Anthropic and newer OpenAI models.

## Provider defaults (for orientation, not a Copilot guarantee)

| Provider | Default cache lifetime | Longer option |
| --- | --- | --- |
| Anthropic (Claude) | 5 minutes, refreshed for free on every hit | 1 hour (paid write at a higher rate) |
| OpenAI (GPT-5.6 and newer) | 30 minutes | 12 hours |
| OpenAI (older models) | in memory, about 5-10 minutes idle, at most 1 hour | 24 hours (extended retention) |

GitHub's price list bills Anthropic cache writes at 1.25x the input price, which matches Anthropic's 5-minute cache write rate. Our inference: Claude models in Copilot most likely use the 5-minute cache. Not documented by GitHub.

The Copilot SDK reports the real values per call: the `assistant.usage` event carries `cacheReadTokens`, `cacheWriteTokens` and `cacheExpiresAt`.

## What invalidates the cache

From GitHub's "Optimize AI usage" guide:

- Switching the model mid-session ("A different model can't reuse another model's cache").
- A pause longer than the cache lifetime: "Even a short break can mean the full context is sent again on your next request."
- Changing reasoning effort, context size, or the enabled tools and MCP servers during a session. Set them before you start.
- "Compaction does not guarantee cache reuse."

Practical rules:

1. Pick the model, reasoning effort and MCP servers before the first prompt; for a different setup, start a new session.
2. Before a long break in a big session, finish the step and save the plan or progress to a file in the repo. After the break, start a fresh session from that file instead of resending a huge, uncached context.
3. In VS Code, the **Agent Debug Logs - Cache Explorer** shows why a request missed the cache.

## What does persist between sessions (not the prompt cache)

- **Copilot CLI sessions**: stored locally in `~/.copilot/session-state` (follows `COPILOT_HOME`). Resume with `copilot --resume[=<id>]` or `copilot --continue`; clean up with `/session prune`, `/session delete`, `/session delete-all`. No documented automatic expiry. The MCP tool cache drops entries older than 14 days (CLI 1.0.123, 2026-12-08).
- **VS Code chat history**: stored locally. Syncing sessions to GitHub.com is experimental and off by default; synced sessions stay until you delete them.
- **Remote workspace index** (code search): built per GitHub repository and reused by everyone working on that repository.
- **Copilot Memory**: repository facts expire 90 days after they were created or last upvoted; owners can set 7-180 days (the lower org/enterprise value wins). Facts are shared with collaborators on that repository. Rules that must always apply belong in custom instructions or `AGENTS.md`, not in memory.

## Sources

- [GitHub - Optimize AI usage (prompt caching)](https://docs.github.com/en/copilot/tutorials/optimize-ai-usage)
- [GitHub - Models and pricing](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [GitHub - Billing for organizations and enterprises](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/billing)
- [GitHub - Copilot SDK streaming events (`assistant.usage`)](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/streaming-events)
- [GitHub - Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)
- [Copilot CLI changelog](https://github.com/github/copilot-cli/blob/main/changelog.md)
- [VS Code - Session history](https://code.visualstudio.com/docs/agents/run/sessions/session-history)
- [Anthropic - Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [OpenAI - Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
