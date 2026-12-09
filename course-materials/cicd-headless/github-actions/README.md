# GitHub review workflows: Community PR-Agent with OpenRouter or Azure AI Foundry

Two ready workflows run the same reviewer, **Community PR-Agent v0.47.0** (independently maintained under MIT, not commercial Qodo), with a different model provider:

| Workflow | Model provider | Required secret | Use it when |
|---|---|---|---|
| [pr-agent-openrouter-review.yml](pr-agent-openrouter-review.yml) | [OpenRouter](https://openrouter.ai/), `openai/gpt-6-luna` (GPT-6 Luna) | `OPENROUTER_API_KEY` | The course and your own fork: one key with a credit limit |
| [pr-agent-azure-ai-foundry-review.yml](pr-agent-azure-ai-foundry-review.yml) | Azure AI Foundry (an Azure OpenAI deployment, e.g. GPT-6 Luna) | `AZURE_OPENAI_API_KEY` | Your company runs its models in Azure |

Each workflow is skipped with a "secret not configured" notice when its secret is missing, so both can live in `.github/workflows/` and only the one whose secret you set runs. Set only one secret to avoid duplicate reviews and charges. The same reviewer for other CI platforms is in the [PR-Agent (Qodo) exercise](../PR-Agent-Qodo/README.md). The historical [qodo-pr-agent-review.yml](qodo-pr-agent-review.yml) is a separate Anthropic example; its filename is retained for older course links.

## Option A: OpenRouter (used in the course)

1. Sign in to [OpenRouter](https://openrouter.ai/), create an API key under **Keys** and give it a **credit limit**. A key shared by the trainer is for the course only and is revoked afterwards.
2. Never paste the key in a file, commit, PR comment or chat. Put it only in the repository's secret store.
3. Add it in your own repository: **Settings → Secrets and variables → Actions**.

| Kind | Name | Value |
|---|---|---|
| Secret | `OPENROUTER_API_KEY` | Your OpenRouter API key |
| Optional variable | `OPENROUTER_MODEL` | Default `openai/gpt-6-luna` (an OpenRouter model ID) |
| Optional variable | `REVIEW_MAX_TOKENS` | Default `250000` input tokens per model call |

The endpoint is fixed to `https://openrouter.ai/api/v1`. PR-Agent reads the key from `OPENAI__KEY` and the model from `CONFIG__MODEL=openai/<OPENROUTER_MODEL>`: the `openai/` prefix selects its OpenAI-compatible client, so the full value `openai/openai/gpt-6-luna` is correct.

## Option B: Azure AI Foundry (your company's Azure)

1. Open Azure AI Foundry with the subscription you intend to bill. Create or select an Azure OpenAI resource and a model deployment. Select an OpenAI model **sold directly by Azure**; Marketplace offers may have different billing and credit eligibility. Check your subscription's credit terms.
2. Use `gpt-6-luna` if available in your approved region and quota. Create a deployment with a name you choose, e.g. `course-review-luna`. The deployment name and underlying model ID are separate values, even when they happen to match.
3. On the resource's **Keys and Endpoint** page, copy its resource root endpoint and one API key. Never paste the key in a file, commit, PR comment or chat. Verify the resource networking permits your GitHub-hosted runner; private endpoints require a runner with network access.
4. Add the values below in your own repository: **Settings → Secrets and variables → Actions**. Repository variables are suitable for endpoint/deployment/model; only the key must be a secret.

| Kind | Name | Example / purpose |
|---|---|---|
| Secret | `AZURE_OPENAI_API_KEY` | API key of this Azure resource; not an OpenAI Platform key |
| Variable | `AZURE_OPENAI_ENDPOINT` | `https://YOUR-RESOURCE.openai.azure.com` (resource root, without `/openai/v1`, deployment path, or query) |
| Variable | `AZURE_OPENAI_DEPLOYMENT` | `course-review-luna` (exact Azure deployment name) |
| Variable | `PR_AGENT_MODEL` | `gpt-6-luna` (underlying model ID, without `azure/`) |
| Optional variable | `AZURE_OPENAI_API_VERSION` | Default `2025-04-01-preview`, used by this versioned Azure integration |
| Optional variable | `PR_AGENT_MAX_TOKENS` | Default `250000` input tokens per model call |

Azure also offers a current v1 API with `/openai/v1` and no dated `api-version`. This example uses PR-Agent's native Azure deployment configuration instead: `OPENAI__API_TYPE=azure`, root `OPENAI__API_BASE`, separate `OPENAI__DEPLOYMENT_ID`, and a dated API version. Do not mix the two URL conventions. `PR_AGENT_MODEL` configures model capabilities/token counting; `AZURE_OPENAI_DEPLOYMENT` selects the actual billed Azure deployment. They must describe the same model.

## Shared behaviour

Both workflows add the chosen model to PR-Agent's reasoning/no-temperature lists. They set a budget of 250,000 input tokens per model call and review a larger diff in up to 4 chunks; PR-Agent's own default of 32,000 made it skip most files of a large PR. A request above 272k input tokens moves `gpt-6-luna` to long-context pricing, which is why the default stays under that line (validated, at most 1,050,000). Fallbacks are disabled, so an unavailable model fails instead of using an unexpected provider. Switching models may require different reasoning settings; test the new combination before automatic use.

## Activate and test your fork

1. Fork the course repository and enable Actions in **your fork**. Secrets and variables are not inherited: add the secret (and for Azure the variables) in the fork. GitHub's built-in `GITHUB_TOKEN` is supplied automatically for each job.
2. If the workflow is not already present, copy it to `.github/workflows/` under the same file name and commit it to the fork's default branch. Manual dispatch requires the workflow on that branch.
3. Create an open, non-draft PR from a branch **inside your fork**, targeting its default branch. Use a small synthetic change with an intentional defect. PRs from another fork are skipped.
4. Choose **Actions → Community PR-Agent OpenRouter Review** (or **Azure AI Foundry Review**) **→ Run workflow**, enter that PR's number, and select the default branch. Without its secret the job succeeds with a "skipped: secret not configured" notice. With the secret present, missing or invalid settings fail before a model call; closed/draft PRs and foreign repository heads are rejected.
5. Check both the workflow conclusion and the actual review comment. A successful job alone does not prove the model gave useful feedback. Confirm the defect is identified, the run details show the configured model, and the reviewed commit is current.
6. Fix the defect and push another commit. Confirm the automatic `synchronize` path updates the persistent review comment; then use `/review` with current write/maintain/admin repository permission to check the comment-command path. Existing comments should be updated, not multiplied.

The automatic path uses the digest-pinned GitHub-action image. Manual dispatch uses the matching digest-pinned CLI image because the upstream action runner does not handle `workflow_dispatch`. Initial automatic runs perform only `/review`; `/describe`, `/improve` and `/ask` remain explicit maintainer commands. Comment triggers check the author's current repository permission through the GitHub API; read/triage relationships alone are insufficient. They can add API usage. Neither path checks out or executes reviewed PR code. Job-level concurrency prevents unrelated comments from cancelling active reviews.

The workflows grant read access to repository contents and write access to PR/issue feedback. Repository/global PR-Agent settings and extra repository context are disabled so the example uses the trusted workflow configuration. Model output remains advisory; keep tests, scanners and human approvals.

For the Anthropic example, set secret `ANTHROPIC_API_KEY` and variable `PR_AGENT_MODEL` to an available `anthropic/<model-id>` instead. It performs review, description and suggestions automatically; that consumes more model calls. It also fails fast without the key/model. Do not run it with the Azure workflow's `PR_AGENT_MODEL` value: their model ID formats differ.

## Checks and evidence

```bash
uv run --with pyyaml python -m unittest discover -s course-materials/cicd-headless/github-actions -p 'test_*.py' -v
actionlint course-materials/cicd-headless/github-actions/pr-agent-openrouter-review.yml course-materials/cicd-headless/github-actions/pr-agent-azure-ai-foundry-review.yml
```

Offline contracts execute the actual preflight of both workflows with a fake GitHub CLI and a synthetic key: the missing-secret skip, the secret gate on every later step, missing or invalid settings, the token budget range, comment-command permissions, and rejection of closed/draft/fork PRs. The OpenRouter test also checks the OpenRouter endpoint and GPT-6 Luna defaults.

Live pilot of the Azure AI Foundry workflow on GitHub, **2-3 October 2026**, with a `gpt-6-luna` deployment:

- Automatic PR-open run succeeded. The model identified the intentionally inverted owner check in a synthetic authorization fixture (1,634 input / 242 output tokens; one model call).
- Large-PR run: with the 250,000-token budget and chunking, a 438,500-token diff (306 files) was reviewed in 2 calls with no files skipped for budget. With the earlier 32,000 limit the same PR had 261 files skipped.
- Manual dispatch, the `synchronize` update and a maintainer `/review` succeeded; the same review comment was updated after fixing the defect.

The OpenRouter workflow keeps that job structure, image digests, budget and chunking; its OpenRouter request path with `openai/gpt-6-luna` was run against a GitHub PR with the same PR-Agent version through the [local launcher](../PR-Agent-Qodo/README.md#local-run-no-ci-needed). The synthetic validation PRs are disposable and are not merged.

## Primary sources

- [Community PR-Agent repository and v0.47.0 release](https://github.com/The-PR-Agent/pr-agent/releases/tag/v0.47.0)
- [PR-Agent configuration template](https://github.com/The-PR-Agent/pr-agent/blob/v0.47.0/pr_agent/settings/.secrets_template.toml) and [GitHub action runner](https://github.com/The-PR-Agent/pr-agent/blob/v0.47.0/pr_agent/servers/github_action_runner.py)
- [OpenRouter API quickstart](https://openrouter.ai/docs/quickstart)
- [Azure OpenAI API lifecycle and URL conventions](https://learn.microsoft.com/en-us/azure/foundry/openai/api-version-lifecycle), [models sold directly by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)
- [GitHub Actions secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets), [workflow dispatch](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
