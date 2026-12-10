# Session summary 9.12.2026 - Advanced Work with GitHub Copilot

The session ran online on 9.12.2026 in English, 09:05-17:08 (Europe/Warsaw), with breaks 11:03-11:31 and 13:02-13:18. The full transcript is in [session-transcript-2026-12-09.md](session-transcript-2026-12-09.md). Participant names have been removed.

Course page with all materials:
https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/

Exercises:
https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/exercises.html

## What we covered

1. **Agents and harnesses (from 09:18)**
   - The patterns shown on Copilot carry over to Claude, Codex, Antigravity and other agents. Some details differ.
   - A harness is the program that controls the LLM and turns it into an agent, like a harness that steers a horse.
   - Freehand, a new minimal harness from Microsoft Research, came out a few days before the course. It gives the model a shell, its own memory and a cost meter, and lets it decide everything else. The paper reports that it beats the first-party harnesses of Codex, Claude Code and Gemini CLI at lower cost with frontier models: https://microsoft.github.io/FreeHand/
2. **Copilot CLI, headless mode and the new harness architecture (from 09:32)**
   - Install with the MSI release if winget and npm are blocked on your machine. Start it with `copilot` in any folder; that folder becomes the working directory.
   - Headless mode: `copilot -p "<prompt>"` with silent or JSON output, for CI/CD, local automation and delegation from other agents. Continue a session with its ID.
   - A CLI's `--help` always matches the installed version. That is one reason CLIs can beat MCP servers as agent tools.
   - Agents now run in a background process. The TUI and the VS Code window are only interfaces, similar to tmux, so closing the window does not stop the agent.
   - The "Local" harness is the old way and will be removed in February 2027. Use the Copilot harness, or the Claude or Codex harness where your company allows them.
3. **Safe access for agents (from 10:04)**
   - The safest setup is a separate machine, then a VM or a container. Running agents directly on your laptop carries the most risk. Agents may pursue a goal in ways you did not intend.
   - Use a fine-grained PAT limited to selected repositories. The course set: Actions read, Contents write, Issues write, Pull requests write, Workflows write. Protect `main` and production branches with branch rules, not with the token.
   - Log `gh` in with that token (`gh auth login`, HTTPS, Git credentials enabled). Browser login would give the agent almost all your rights.
   - Shell mode in Copilot CLI: `!` runs a command and its output goes into the agent's history, for example `!gh auth status`.
4. **How LLMs work and why tokens matter (from 10:31)**
   - The model cannot learn after its knowledge cutoff (polar-expedition analogy). Give it current context with tools: CLI `--help`, Context7, web search.
   - Models predict the next token, like phone autocomplete.
   - Models see token IDs, not letters, so they cannot reliably count characters ("strawberry"). Give them a tool such as Python for exact counts.
   - The same text takes more tokens in Polish and most other languages than in English. Prompting in English saves context window.
5. **Context window, cache and cost (from 10:58)**
   - The model remembers nothing between requests. The harness re-sends the whole conversation every time (the clerk sending the full case file to an expert).
   - `/context` in Copilot CLI shows the system prompt, system tools, MCP tools, skills, instructions, messages, free space and the autocompact buffer. The demo session with GPT-6 Luna had a 272,000-token window.
   - MCP tools and skills load lazily: only names and descriptions until they are needed.
   - After compaction the full history is still in the session files. Ask the agent to search them if it forgets something.
   - Cache reads cost a fraction of the input price, but cached input is usually the largest item on the bill. Reading dominates cost, so delegate research to cheaper models. Cache lifetime: see [How long does Copilot's cache last?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#prompt-cache)
6. **Managing long sessions (from 11:47)**
   - Use `/rewind` in the CLI, or edit the earlier prompt in VS Code, instead of adding a correction. A short correction gets little attention next to a long history of the mistake.
   - Lost in the middle: information in the middle of a long context gets missed. The start and the end get the most attention.
   - Spec-driven development: put the key information (PRD, ADR, plan) at the start of a session. Instructions, skills and MCP tools are not compacted, only messages.
   - New topic, new session. `/compact` accepts focus instructions.
7. **From writing code to orchestrating agents (from 12:32)**
   - The trainer has written almost no code by hand for about a year. "Context engineering" replaces prompt engineering.
   - Agents window: sessions on the left, chat in the centre, diff, files, browser and terminal on the right. It supports cloud, WSL and SSH sessions and sessions from different projects.
   - Use WSL for faster file operations. If you stay on Windows, try Dev Drive.
   - The Claude harness in VS Code uses Claude settings, not Copilot instructions.
8. **Permissions: manual, Assisted, allow all (from 12:53)**
   - Manual approval gives an illusion of control: people stop reading and click "yes". Agents also write and run whole scripts ("code mode"), which makes manual review harder.
   - Assisted permissions use an LLM judge and ask you only when unsure. Allow all is only for CI or isolated VMs. Cost: see [Do Assisted permissions cost extra?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#auto-mode-cost)
   - Allow and deny lists in the settings override the judge. Ask the agent to edit them. `/permissions` in the CLI.
9. **Instructions: copilot-instructions.md and AGENTS.md (from 13:24)**
   - User-level `copilot-instructions.md`: short, generic preferences for every Copilot session.
   - `AGENTS.md` is read by most agents, so it is the trainer's default for project rules and workflow.
   - Add a rule only after you see a problem. Leave out what agents can discover themselves (folder tree, versions), because it goes stale.
   - `/init` gives a shallow scan and misses workflow rules. Write the file yourself or with a skill.
10. **A workflow for quality (from 13:51)**
    - Point agents at documents: PRD, ADR, design system.
    - Search order for docs: CLI `--help`, then Context7, then web search.
    - TDD (red, then green). Agents write too many tests, so plan regular cleanups.
    - Add manual-style QA with Playwright CLI: one action at a time, with screenshots. Do not mock end-to-end tests.
    - "Software factory": humans own the spec at the start and the validation at the end; the middle can run automatically.
11. **Skills (from 14:20)**
    - A skill is a folder with `SKILL.md`. Write the description as a trigger ("use when..."), not a summary. Move long or one-time parts to `references/`. Scripts give deterministic steps.
    - Loading is not guaranteed: hooks and permissions are deterministic, AGENTS.md is always loaded, skills load on demand. If a skill does not trigger, improve its description first and keep the number of skills small.
    - The skills CLI is both a search engine (with security scans) and a manager. Install at project level, commit the lock file, update with the CLI.
    - The best skills come from your own finished sessions. Ponytail (avoid over-engineering) was recommended.
12. **Worktrees, legacy code and subagents (from 15:34)**
    - A worktree is a branch checked out in a separate folder. Remove it with `git worktree remove`, never by deleting the folder. Costs: dependencies are installed again, and several builds or dev servers may run at once.
    - The legacy-codebase-workflows skill produced three artifacts for `app/`: RepoMap (file names and symbols, about 6,000 tokens), a Repomix pack (the whole codebase in one file, about 50,000 tokens) and a Graphify code graph with an HTML view. A pointer to them goes into AGENTS.md.
    - Orchestrator pattern: a strong model decides, subagents on cheaper models (Sol, Luna, Haiku) read and execute.
    - Screenshots can cost fewer tokens than the same content as text.
13. **Context7 and MCP (from 16:12)**
    - Context7: semantic search over the docs and code of many libraries. The free tier has a call limit. The course skill can build a local search backend for your own docs.
    - A repository-level MCP file can be shared with the team. You can write your own MCP server to put internal tools behind one authorisation.
    - Copilot cloud agents: MCP configuration in the repository settings (GitHub and Playwright are built in), with API keys stored as agent secrets.
14. **AI code review in CI/CD (from 16:43)**
    - Qodo PR-Agent (open source) runs in any CI/CD, including GitHub Actions and Azure DevOps.
    - The trainer prefers Sol for code review and Opus or Neon for orchestration.
    - The `respond-to-code-review` skill can run after each PR if AGENTS.md says so.
    - The materials include the course coach skill, a project checklist and a "what goes where" table.

## What we built live

- Forked the course repository, created a fine-grained PAT for the fork and logged `gh` in with it.
- Ran Copilot CLI in headless mode and in shell mode, and had the agent check repository access with `gh`. Several participants could not log in to Copilot CLI; the likely cause is Copilot CLI access not granted in Entra ID, which IT has to fix.
- Tokenizer exercise: compared token counts for an English sentence and its translation.
- Demonstrated `/context`, `/compact` with focus instructions and `/rewind`.
- Ran `/init` as a counter-example.
- Installed the course skills at project level with the skills CLI, with a lock file.
- Extracted the Coders Lab design system with `create-design-system` and Playwright CLI, then had the agent commit and open a PR with a screenshot: [PR #1](https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en/pull/1).
- Configured Assisted permissions to allow deleting `node_modules` (VS Code auto-approve rule; Copilot CLI needs its own config).
- In a worktree, ran the legacy-codebase-workflows skill through subagents and generated RepoMap, Repomix and a Graphify graph: [PR #2](https://github.com/LucasMatuszewski/coderslab-github-copilot-2026-12-en/pull/2).
- Started a PR-Agent GitHub Action with an OpenRouter key. It did not finish live; the finished workflows are now in the repository: [GitHub review workflows](../../cicd-headless/github-actions/README.md).

## Questions from participants

- **What does "headless" mean? (09:48)** Non-interactive: everything is passed as flags, without the TUI. That is what lets automations and other agents use CLIs.
- **Copilot CLI login fails. (09:58, 11:03)** Most likely the account lacks Copilot CLI access in Entra ID. Ask IT to grant it directly or through a group.
- **Do we need a fork? (10:16)** Yes. Clone the fork, so you can select it when you create the PAT.
- **Does each request send the previous context plus the new prompt? (12:04)** Yes, the whole context every time. Most of it is read from cache at a lower price.
- **Is the cache per session, and can sessions share it? (12:12)** Answered after the course: [prompt cache and sessions](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#prompt-cache).
- **So the cache does not save context window? (12:14)** Correct. It saves cost and computation only; the model still needs the whole context.
- **What is the human's role if agents write and verify the tests? (14:03)** It depends on the risk. In finance or safety-critical code, check more by hand. Otherwise humans own the spec and the final validation (PR, CI results, staging, screenshots).
- **Does a skill load automatically if I just ask, e.g. "create the PRD"? (14:31)** Usually, but not always. Improve the description, or call the skill by name.
- **Does installing Playwright CLI need admin rights? (15:04)** npm does not. If npm is blocked, the agent can download the binary and add it to PATH.
- **My company account cannot create repository secrets. (16:53)** Then the organisation has to create them.

## Corrections and additions

A few things I said live were imprecise. Current state (December 2026):

- **Plan mode is not being removed.** `/plan` works in the Copilot harness; after the plan you can choose Implement, **Approve Plan Only** (plan only, no code changes) or Autopilot. What is being removed is the Local harness (deprecated in VS Code 1.146, removed in February 2027).
- **Nested AGENTS.md files** in subfolders are experimental in VS Code. For rules that apply to certain paths, use `.github/instructions/*.instructions.md` with `applyTo`, for example separate files for `**/*.cs` and `**/*.ts`.
- **Manual-only skills work in Copilot too.** Set `disable-model-invocation: true` in the `SKILL.md` header. The model will not load the skill on its own, and you can still run it from the `/` menu.
- **Claude and Codex harnesses in VS Code** are blocked by default in company-managed settings (`vscode.allowedHarnesses`, VS Code 1.147+). They also do not apply Copilot-managed permissions, sandbox or MCP policies. Check your company policy first (`Developer: Policy Diagnostics`).
- **Copilot Fusion:** until **31.12.2026** paid plans get a 30% discount on model costs in Fusion. Fusion bills each model it actually uses at that model's rate.
- **Long-context retrieval numbers (11:56):** I mixed two tests. The first 1M-token model, Gemini 1.5 Pro (February 2024), found a single hidden fact in more than 99.7% of cases at 1M tokens. The 60-70% figure is from finding 100 facts at once: about 70% recall up to 128K and over 60% at 1M, so about a third of the facts were missed. Newest models on OpenAI's 8-needle MRCR v2 test: GPT-6 Astra 96.3% at 512K-1M tokens, Claude Opus 4.6 76% at 1M. Simple needle tests are solved; finding many similar facts or reasoning across a long context still degrades, so put key facts in the prompt. Details: [How much does a model miss in a long context?](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#long-context)
- **Cache lifetime:** GitHub publishes no single cache lifetime. It depends on the model and can be only a few minutes, so a short break may already invalidate it. Details: [prompt cache answer](https://devpowers.com/szkolenia/coderslab/github-copilot-2026-12-en/questions.html#prompt-cache).

## Self-study exercises

All exercises run in VS Code with Copilot on the `app/` folder of this repository.

1. **Path-specific instructions.** Pick one area of `app/` (for example the Angular frontend). Write one rule the agent got wrong there into `.github/instructions/<name>.instructions.md` with an `applyTo` glob. In a new session, edit a file in that area and check in the chat references that the file was loaded.
2. **Long-session hygiene in Copilot CLI.** Run a multi-step task on `app/`, such as a small endpoint and its UI. Check `/context` after each step. When the agent makes a mistake, use `/rewind` instead of a correction. Finish with `/compact` plus focus instructions.
3. **Tune Assisted permissions.** Ask the agent to add allow rules for safe, repeated commands (build, test, deleting `node_modules`) for both VS Code and Copilot CLI. Run a build-and-test task and count how often you are still asked.
4. **TDD plus manual-style QA.** Add a feature test-first (red, then green). Then have the agent check it with Playwright CLI step by step, with screenshots and without mocks.
5. **Orchestrator and subagents.** Give a strong model a research task on `app/` ("map how data flows from the API to the UI") and tell it to delegate all reading to subagents on a cheaper model. Compare the AI Credits used with the same task done without delegation.
6. **Turn a session into a skill.** After exercise 3 or 4, ask the agent to create a project-level skill from the session, including the mistakes it made. Write the description as a trigger, move one-time setup to `references/` and set `disable-model-invocation: true`.
