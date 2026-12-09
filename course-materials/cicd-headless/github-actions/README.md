# GitHub review workflows: Community PR-Agent with OpenRouter

Use [pr-agent-openrouter-review.yml](pr-agent-openrouter-review.yml): Community PR-Agent v0.47.0 with the [OpenRouter](https://openrouter.ai/) endpoint and the **GPT-6 Luna** model (`openai/gpt-6-luna`). The same reviewer for other CI platforms is in the [PR-Agent (Qodo) exercise](../PR-Agent-Qodo/README.md). The historical [qodo-pr-agent-review.yml](qodo-pr-agent-review.yml) is a separate Anthropic example; its filename is retained for older course links. Both run **Community PR-Agent v0.47.0**, independently maintained under MIT, rather than commercial Qodo. Activate only one workflow initially to avoid duplicate reviews and charges.

## Prepare OpenRouter first

1. Sign in to [OpenRouter](https://openrouter.ai/), create an API key under **Keys** and give it a **credit limit**. A key shared by the trainer is for the course only and is revoked afterwards.
2. Never paste the key in a file, commit, PR comment or chat. Put it only in the repository's secret store.
3. Add it in your own repository: **Settings → Secrets and variables → Actions**.

| Kind | Name | Value |
|---|---|---|
| Secret | `OPENROUTER_API_KEY` | Your OpenRouter API key |
| Optional variable | `OPENROUTER_MODEL` | Default `openai/gpt-6-luna` (an OpenRouter model ID) |
| Optional variable | `REVIEW_MAX_TOKENS` | Default `250000` input tokens per model call |

The endpoint is fixed to `https://openrouter.ai/api/v1`. PR-Agent reads the key from `OPENAI__KEY` and the model from `CONFIG__MODEL=openai/<OPENROUTER_MODEL>`: the `openai/` prefix selects its OpenAI-compatible client, so the full value `openai/openai/gpt-6-luna` is correct.

The workflow adds the chosen model to PR-Agent's reasoning/no-temperature lists. It sets a budget of 250,000 input tokens per model call and reviews a larger diff in up to 4 chunks; PR-Agent's own default of 32,000 made it skip most files of a large PR. A request above 272k input tokens moves `gpt-6-luna` to long-context pricing, which is why the default stays under that line. Lower or raise it with `REVIEW_MAX_TOKENS` (validated, at most 1,050,000). Fallbacks are disabled, so an unavailable model fails instead of using an unexpected provider. Switching models may require different reasoning settings; test the new combination before automatic use.

## Activate and test your fork

1. Fork the course repository and enable Actions in **your fork**. Secrets and variables are not inherited: add `OPENROUTER_API_KEY` in the fork. GitHub's built-in `GITHUB_TOKEN` is supplied automatically for each job.
2. If the active workflow is not already present, copy `pr-agent-openrouter-review.yml` to `.github/workflows/pr-agent-openrouter-review.yml` and commit it to the fork's default branch. Manual dispatch requires the workflow on that branch.
3. Create an open, non-draft PR from a branch **inside your fork**, targeting its default branch. Use a small synthetic change with an intentional defect. PRs from another fork are skipped.
4. Choose **Actions → Community PR-Agent OpenRouter Review → Run workflow**, enter that PR's number, and select the default branch. Without `OPENROUTER_API_KEY`, the job succeeds with a "skipped: secret not configured" notice and skips validation and review. With the key present, an invalid model ID, token budget or PR number fails before a model call; closed/draft PRs and foreign repository heads are rejected.
5. Check both the workflow conclusion and the actual review comment. A successful job alone does not prove the model gave useful feedback. Confirm the defect is identified, the run details show the configured model, and the reviewed commit is current.
6. Fix the defect and push another commit. Confirm the automatic `synchronize` path updates the persistent review comment; then use `/review` with current write/maintain/admin repository permission to check the comment-command path. Existing comments should be updated, not multiplied.

The automatic path uses the digest-pinned GitHub-action image. Manual dispatch uses the matching digest-pinned CLI image because the upstream action runner does not handle `workflow_dispatch`. Initial automatic runs perform only `/review`; `/describe`, `/improve` and `/ask` remain explicit maintainer commands. Comment triggers check the author's current repository permission through the GitHub API; read/triage relationships alone are insufficient. They can add API usage. Neither path checks out or executes reviewed PR code. Job-level concurrency prevents unrelated comments from cancelling active reviews.

The workflow grants read access to repository contents and write access to PR/issue feedback. Repository/global PR-Agent settings and extra repository context are disabled so the example uses the trusted workflow configuration. Model output remains advisory; keep tests, scanners and human approvals.

For the Anthropic example, set secret `ANTHROPIC_API_KEY` and variable `PR_AGENT_MODEL` to an available `anthropic/<model-id>` instead. It performs review, description and suggestions automatically; that consumes more model calls. It also fails fast without the key/model.

## Checks and evidence

```bash
uv run --with pyyaml python -m unittest discover -s course-materials/cicd-headless/github-actions -p 'test_*.py' -v
actionlint course-materials/cicd-headless/github-actions/pr-agent-openrouter-review.yml
```

Offline contracts execute the actual preflight with a fake GitHub CLI and a synthetic key. They verify the missing-secret skip, that every later step is gated on the key, the OpenRouter endpoint and GPT-6 Luna defaults, invalid model IDs and PR numbers, the token budget range, comment-command permissions, and rejection of closed/draft/fork PRs.

The workflow keeps the job structure, image digests, token budget and chunking that were run live on GitHub in October 2026 (automatic PR-open run, manual dispatch, a 438,500-token diff reviewed in 2 chunks with no files skipped, the `synchronize` update and a maintainer `/review`). The OpenRouter request path with `openai/gpt-6-luna` was run against a GitHub PR with the same PR-Agent version through the [local launcher](../PR-Agent-Qodo/README.md#local-run-no-ci-needed). The synthetic validation PRs are disposable and are not merged.

## Primary sources

- [Community PR-Agent repository and v0.47.0 release](https://github.com/The-PR-Agent/pr-agent/releases/tag/v0.47.0)
- [PR-Agent configuration template](https://github.com/The-PR-Agent/pr-agent/blob/v0.47.0/pr_agent/settings/.secrets_template.toml) and [GitHub action runner](https://github.com/The-PR-Agent/pr-agent/blob/v0.47.0/pr_agent/servers/github_action_runner.py)
- [OpenRouter API quickstart](https://openrouter.ai/docs/quickstart) and [API keys](https://openrouter.ai/settings/keys)
- [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets), [workflow dispatch](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
