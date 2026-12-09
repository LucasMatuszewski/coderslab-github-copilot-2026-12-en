# Copilot Assisted permissions and Claude Auto Mode in VS Code - who decides and who pays

Checked 2026-12-09 against the live GitHub, VS Code and Claude Code docs. Questions from the group:

1. Does the Claude agent (Claude Agent SDK) charge for Auto Mode in the VS Code Copilot extension?
2. Does Copilot use AI credits when Assisted permissions lets a model decide?
3. Does the Claude agent still use its decision (classifier) model for Auto Mode inside VS Code, as Claude Code CLI does on a Claude subscription?

## Short answers

| | Copilot harness: **Assisted permissions** | Claude harness in VS Code: **Auto Mode** |
| --- | --- | --- |
| Who decides | A separate GitHub reviewer model, **GPT Luna** by default (GPT-6 Luna) | **Claude's own auto mode classifier**, not Copilot's reviewer |
| Extra cost | Yes: each review is a separate request, **about 0.1 AI credits or less** | Depends on the route (below); never free "for nothing" - someone pays the tokens |
| With your own model provider (BYOK) | Review uses your session's model; no AI credits, your provider may charge | Billed by your Anthropic account |
| Enable | Approvals picker: Assisted (Copilot CLI: `/permissions assisted`) | `github.copilot.chat.claudeAgent.allowAutoPermissions` (Preview), then Approvals picker: Auto Mode |

Calls already resolved by your allow/deny rules skip the Assisted review entirely, so good allow-lists also save credits.

## Claude Auto Mode: when is the classifier free?

- In Claude Code, auto mode checks actions such as shell commands and network requests before they run. Where **server-side checks** are on, Anthropic's API performs them inside the session's own model requests, **at no charge**. On Pro, Max, Ultra and Team plans in Claude Code you always get this.
- When the server's checks don't reach the session, Claude Code makes **its own classifier requests**, which count as token usage. The docs name the most common cause: an **LLM gateway or proxy** between Claude Code and the API that strips headers or fields (`anthropic-beta`, `safeguards`, `safeguard_results`).
- VS Code release notes for the Claude agent say: "A separate classifier request reviews actions before they run". So yes: the classifier is still used inside VS Code.
- **Copilot-routed Claude models** (billed through your Copilot subscription) reach Anthropic through GitHub's service, i.e. through a gateway. Neither GitHub nor VS Code documents whether the server-side checks pass through. If they don't, the classifier calls are ordinary model requests on the Copilot bill (AI credits). **Not confirmed - treat it as a cost until measured.**
- **BYOK with an Anthropic API key**: billed by Anthropic; server-side checks apply where Anthropic has rolled them out for that credential.
- A Claude Pro/Max subscription is **not** a documented way to sign in to the Claude agent in VS Code Copilot: the options are your Copilot subscription or your own provider key.

How to measure it yourself: run the same small task twice in a Claude session in VS Code, once in Auto Mode and once in Edit Automatically, and compare AI credit usage in GitHub's usage report.

## Copilot billing context (Dec 2026)

- Since June 1, 2026 Copilot bills by tokens in **AI Credits** (1 credit = $0.01): input, output and cached tokens at each model's rate. Premium requests with multipliers remain only on legacy annual Pro/Pro+ plans.
- Business: 1,900 credits per user per month, Enterprise: 3,900, pooled across the organization. Code completions and next edit suggestions stay unlimited on paid plans.
- Third-party coding agents (including the Claude harness on Copilot models) use AI credits.

## Practical recommendation

- Use Assisted permissions in Copilot sessions: about 0.1 credit per reviewed call is far cheaper than a mistake, and good allow/deny rules cut the number of reviews.
- Use Auto Mode in the Claude harness only on a branch you can throw away; "its assessment can make mistakes" (VS Code docs).
- For fully unattended runs use a sandbox or a VM, not Bypass Permissions on your laptop.

## Sources

- [GitHub - Allowing safe commands (Assisted permissions, GPT Luna, AI credits)](https://docs.github.com/en/copilot/concepts/customizations/allowing-safe-commands)
- [GitHub changelog - Assisted permissions GA (2026-10-26)](https://github.blog/changelog/2026-10-26-github-copilot-assisted-permissions-generally-available/)
- [VS Code - Approvals and permissions (Claude permission modes)](https://code.visualstudio.com/docs/agents/run/approvals)
- [VS Code - Agent harnesses (billing through Copilot or your provider)](https://code.visualstudio.com/docs/agents/run/agent-harnesses)
- [VS Code - AI settings reference](https://code.visualstudio.com/docs/agents/reference/ai-settings)
- [Claude Code - Permission modes and server-side classifier review](https://code.claude.com/docs/en/permission-modes)
- [Claude Code - Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing)
- [GitHub - Models and pricing (AI credits)](https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing)
- [GitHub changelog - Copilot is moving to usage-based billing](https://github.blog/changelog/2026/04/27/github-copilot-is-moving-to-usage-based-billing/)
