# UPDATES !!!

## After the workshop (10 December 2026)

**Transcript and summary of the 9.12 session:**

- [Session summary](course-materials/session-notes/2026-12-09-session-EN/session-summary-2026-12-09.md) - what we covered, what we built, your questions, corrections and self-study exercises.
- [Session transcript](course-materials/session-notes/2026-12-09-session-EN/session-transcript-2026-12-09.md) - full transcript with Polish clock times, participant names removed.

**New slides on long context and local models:**

- [Context rot (animation)](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_01b_How_LLMs_Work.html#11): how quality drops as the context grows, with current results for GPT-5.6 Sol, Claude Opus 5 and Gemini 3.7 Flash, and why rewinding beats correcting.
- [1M tokens: a bigger window, thinner attention](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_01b_How_LLMs_Work.html#12) and [7 rules for working with an agent](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_01b_How_LLMs_Work.html#14).
- [Local models (optional deck)](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_02b_Local_Models.html): what fits in memory, hardware and speed with measured M5 Max numbers, 4-bit vs 8-bit quality, and many agents at once.
- New answer: [How much does a model miss in a long context?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#long-context)

## During the workshop (9 December 2026)

**Work from the workshop:**

- Coders Lab design system extracted with the Playwright CLI: [PR #1](https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en/pull/1), branch `feat/coderslab-design-system`.
- Legacy codebase artifacts for `app/src` (RepoMap, Repomix pack and Graphify code graph): [PR #2](https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en/pull/2), branch `agents/legacy-codebase-workflow-visualization`.
- The `main` branch stays the starting point of the course, with materials and updates.

**New answers to your questions:**

- [How long does Copilot's cache last, and is it shared between sessions?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#prompt-cache)
- [Do Assisted permissions and Claude's Auto Mode cost extra in VS Code?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#auto-mode-cost)
- Full research with sources: [prompt cache and sessions](course-materials/Research/copilot-prompt-cache-and-sessions-2026-12-09.md), [Assisted permissions and Claude Auto Mode costs](course-materials/Research/copilot-assisted-permissions-and-claude-auto-mode-billing-2026-12-09.md).
- Updated slides: [Copilot permissions](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_03_Tools.html#3), [compaction and prompt cache](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/Deck_02_AI_Basics.html#18).

**AI code review in GitHub Actions (PR-Agent):**

- New [OpenRouter workflow](.github/workflows/pr-agent-openrouter-review.yml) with GPT-6 Luna: one repository secret with your OpenRouter key.
- The [Azure AI Foundry workflow](.github/workflows/pr-agent-azure-ai-foundry-review.yml) for models deployed in your company's Azure.
- Each one runs only when its secret is set. Setup for both: [GitHub review workflows](course-materials/cicd-headless/github-actions/README.md).

---

# Advanced Work with GitHub Copilot (Coders Lab)

**Course materials: [devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/)**

- [Scope and all materials](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/index.html#decks)
- [Slide decks](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/index.html#decks)
- [Prompt library](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/prompts.html) · [Exercises](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/exercises.html) · [Checklists](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/checklists.html) · [AI glossary](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/ai-glossary.html)
- [Answers to questions from the workshop](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html)

This is the participant repository for the "Advanced Work with GitHub Copilot" workshop (Coders Lab): Wednesday, 9 December 2026, online, 09:00-17:00 (Europe/Warsaw), with a break at 11:00-11:15 and lunch at 13:00-13:30.

The main tool is **GitHub Copilot in VS Code**, plus **Copilot CLI**. You work on one exercise application all day, from preparing the repository for agents to a reviewed pull request.

What you will find here:

- `app/` - the exercise application `TodoApp`, a Clean Architecture solution (.NET 10, Angular 22, SQLite). It deliberately has no `app/AGENTS.md`, so you can practise preparing an undocumented repository for agents, as in many real team repositories.
- `course-materials/` - an extra library for after the workshop: Copilot, Claude Code, OpenAI Codex CLI and other agent tools, configuration examples, hooks, CI/CD and ready-made prompts.

After the workshop you can also practise building a new application from scratch (PRD -> ADR -> plan -> implementation) with the resources in `assets/` and the prompts in `course-materials/`.

## Exercise application (`app/`)

The `app/TodoApp.slnx` solution has these layers:

- `app/src/Domain/` - entities, value objects, exceptions and domain rules.
- `app/src/Application/` - use cases (commands, queries, validation, interfaces).
- `app/src/Infrastructure/` - data access (EF Core + SQLite) and identity.
- `app/src/Web/` - the ASP.NET Core API and the Angular 22 client in `app/src/Web/ClientApp/`.
- `app/src/AppHost/`, `app/src/ServiceDefaults/`, `app/src/Shared/` - .NET Aspire hosting, shared configuration and shared code.
- `app/tests/` - unit tests (`Domain.UnitTests`, `Application.UnitTests`), integration, functional and acceptance tests.

You need the .NET 10 SDK (`dotnet --list-sdks` should list a 10.x version) and Node.js LTS. Check the build once before the workshop, one command at a time:

```powershell
dotnet build app/TodoApp.slnx
```

```powershell
dotnet test app/tests/Application.UnitTests
```

For the Angular client (Windows PowerShell 5.1 does not support `&&`, so run the commands one by one; in Bash or PowerShell 7 you can chain them with `&&`):

```powershell
Set-Location app/src/Web/ClientApp
```

```powershell
npm ci
```

```powershell
npm run build
```

## Getting started (Windows / VS Code)

You also need the [GitHub CLI](https://cli.github.com/) (`gh`): agents use it as a tool for issues, pull requests and CI, and Exercise 0 sets it up with a fine-grained personal access token scoped to your fork (steps on the [exercises page](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/exercises.html#ex-s00)).

Clone the repository. To push your own changes and try the Copilot cloud agent, first create [your own fork on GitHub](https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en/fork) and clone it with `gh repo clone YOUR-LOGIN/coderslab-github-copilot-2026-12-en` instead. Open PowerShell in the folder where you keep projects and run the commands in order:

```powershell
git clone https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en.git
```

```powershell
Set-Location coderslab-github-copilot-2026-12-en
```

```powershell
git switch -c feat/my-workshop
```

```powershell
code app
```

Each command has its own block because Windows PowerShell 5.1 does not support `&&`, and long pasted commands break easily. For the exercises, open only the `app/` folder in VS Code (`code app` or **File > Open Folder**) and trust the folder: Copilot then treats `app/` as a separate repository with no agent instructions, like many repositories in your team. Run Copilot CLI from the `app/` folder too. Before you give an agent any data or keys, read [Safety rules and limits](#safety-rules-and-limits).

## Extra materials library

The `course-materials/` folder holds a large library of full prompts, synthetic data, checklists, example configurations and materials about other agent tools (including **Claude Code** and **OpenAI Codex CLI**). It is for reading and rollout after the workshop, not a list of tools required today. [The full historical prompts](course-materials/Prompt%20examples/) are kept unabridged: check older facts about products, licences and commands before you use them. While you work on `app/`, the agent should not browse `course-materials/` on its own: the PRD, ADR and instruction files there are examples, not requirements for this project. Open a specific file only when you ask for it.

The library also contains **archived materials from earlier courses (including Claude Code and Codex)**: [notes](course-materials/Course%20INDEX%20-%20AI%20in%20Programming.md), [a quiz](course-materials/quizzes/day-1-anonymous-ai-basics-quiz.md), [configuration examples](course-materials/agent-configs/claude/) and [a PDF glossary (Polish)](course-materials/AI%20dla%20Programist%C3%B3w%20-%20S%C5%82ownik%20przed%20szkoleniem.pdf). Treat them as sources to reuse after the workshop, **not as the current configuration of this course**. Check and adapt example settings and scripts before you run them.

The [materials guide](course-materials/COURSE-GUIDE.md) maps the whole library. The optional `course-coach` skill (install it with `npx --yes skills@latest experimental_install` if your environment allows `npx`) explains concepts, points you to materials, builds a post-course learning plan and makes flashcards and quizzes. Ask the agent: "Use course-coach: ...".

Pick the material for your task:

- **Prompts and planning (including the optional build-from-scratch exercise after the course):** [PRD](course-materials/Prompt%20examples/PRD-electronics-returns-complains-app.md), [ADR](course-materials/Prompt%20examples/ADR-generation-typescript-vercel-ai-sdk.md), [implementation plan](course-materials/Prompt%20examples/Plan-SubAgents-matrix-dependency-map.md), [a proposed planning skill](https://github.com/EdukeyTeam/agent-toolbox/pull/28) (open PR).
- **Agent configurations:** [settings, permissions, profiles and Bash/PowerShell shortcuts](course-materials/agent-configs/).
- **Codex on Windows (extra):** [setup and smoke test](course-materials/agent-configs/codex/WINDOWS-QUICKSTART.md), [sandbox and known limits](course-materials/Research/codex-sandbox-facts-and-limitations-2026-11-06.md).
- **Hooks and approvals:** [file protection and hook examples](course-materials/hooks-example/), [Context7](course-materials/hooks-example/context7/), [permissions vs hooks](course-materials/hooks-example/context7/permissions-vs-hooks.md).
- **CI/CD and code review:** [overview of examples](course-materials/cicd-headless/), [agent code review in different CI systems](course-materials/cicd-headless/agent-review/), [PR-Agent and Qodo](course-materials/cicd-headless/PR-Agent-Qodo/), [Codex and Bitbucket](course-materials/cicd-headless/codex-bitbucket/).
- **Extra exercises and reading:** [synthetic data](course-materials/exercise-data/), [agent workflows and saving tokens](course-materials/Research/agent-workflows-and-token-budget-2026-10-24.md).

All examples are optional: cloning the repository installs no hooks or profiles. Before you run anything, read the material's instructions and check the tool version and your organization's policy.

## Safety rules and limits

Use synthetic data only. Do not paste or commit secrets, API keys, private tickets, customer data, personal data or company production code. Before you give an agent context, check your organization's policy and the access scope. Review every diff, test result and the permissions of proposed tools. Never weaken or delete tests to hide unfinished or broken behaviour.

Availability of cloud agents, MCP servers, CLI tools and the AI Credits pool depends on your plan and organization policies. The agent in the IDE and the agent in the cloud are separate environments. Features in the editor can differ from the CLI and other IDEs. Tool commands and settings change fast, so check them against the vendor's current documentation.

Trainer: Łukasz Matuszewski · [LinkedIn](https://www.linkedin.com/in/lukaszmatuszewski/) · [X](https://x.com/mrLumatic)
