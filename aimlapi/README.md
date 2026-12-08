<!-- Copy of the repository README for the Hermes plugin marketplace, which reads the README from this folder (subdir: aimlapi). Edit the root README.md and copy it here. -->
# AI/ML API for Hermes Agent

![AI/ML API plugin for Hermes Agent: 10,000+ models and tools](https://raw.githubusercontent.com/aimlapi/hermes-provider-aimlapi/main/assets/banner.jpg)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/aimlapi/hermes-provider-aimlapi/blob/main/LICENSE)
[![Hermes Plugin](https://img.shields.io/badge/Hermes-plugin-8A2BE2)](https://hermes-agent.nousresearch.com/marketplace)
[![Latest release](https://img.shields.io/github/v/release/aimlapi/hermes-provider-aimlapi)](https://github.com/aimlapi/hermes-provider-aimlapi/releases/latest)
[![CI](https://github.com/aimlapi/hermes-provider-aimlapi/actions/workflows/ci.yml/badge.svg)](https://github.com/aimlapi/hermes-provider-aimlapi/actions/workflows/ci.yml)
[![Hermes >= 0.22.0](https://img.shields.io/badge/Hermes-%3E%3D%200.22.0-8A2BE2)](https://docs.aimlapi.com/integrations/hermes)
[![Python](https://img.shields.io/badge/python-stdlib%20only-lightgrey)](#development)
[![AI tools and models](https://img.shields.io/badge/AI%20tools%20%26%20models-10%2C000%2B-orange)](https://aimlapi.com/models)

**One API key and 10,000+ AI tools & models: GPT, Claude, Gemini and more, plus optional MCP tools for web search, page scraping, SEO data (Ahrefs, DataForSEO) and social data, all inside [Hermes Agent](https://hermes-agent.nousresearch.com).**

![Demo: an SEO audit in Hermes Agent using AI/ML API tools](https://raw.githubusercontent.com/aimlapi/hermes-provider-aimlapi/main/assets/demo.gif)

<sub>Animated walkthrough, not a screen recording. Tool prices in it are examples: DataForSEO page checks have a fixed price, while Ahrefs tools are billed at Ahrefs' cost for each call.</sub>

Official [AI/ML API](https://aimlapi.com) provider plugin for Hermes Agent, maintained by aimlapi.com. It adds `aimlapi` as a model provider over an OpenAI-compatible endpoint, so you can switch between GPT, Claude, Gemini, DeepSeek, Qwen, Grok, Kimi and more without changing keys or code, and with one extra step it gives your agent web search, page scraping and SEO tools through the AI/ML API MCP server. It touches no Hermes core files and has no dependencies beyond the Python standard library.

```bash
hermes plugins install aimlapi
hermes model    # pick aimlapi.com, paste your key from https://aimlapi.com/app/keys
```

## Why use it

- **One key for everything.** 10,000+ AI tools & models: chat, reasoning, vision, image, video, audio, embeddings and OCR models from OpenAI, Anthropic, Google, DeepSeek, Qwen, Moonshot, xAI and others, plus ready-made tools: web search, page scraping, SEO data (Ahrefs, DataForSEO), social media data, company data and maps.
- **Guided setup in `hermes model`.** Paste a key, or create an account and top up from the same step (payment opens on the aimlapi.com / Stripe checkout page in your browser).
- **Always-current model list.** The picker reads the live catalog and shows tool-capable chat models, with a curated fallback if the API is unreachable.
- **Optional MCP tools (off by default).** Web search, page scraping and content extraction, SEO data (Ahrefs keyword research, backlinks and Domain Rating; DataForSEO backlinks and on-page checks), social media data, company data and maps, through the AI/ML API Toolbox.
- **Safe by default.** No shell commands, no background processes, no self-update. You only pay for tool runs (searching and inspecting tools is free), and billed MCP calls ask before they run.

## Install

```bash
hermes plugins install aimlapi
```

<details>
<summary>Other ways to install</summary>

Manual:

```bash
git clone https://github.com/aimlapi/hermes-provider-aimlapi.git
mkdir -p ~/.hermes/plugins/model-providers
cp -r hermes-provider-aimlapi/aimlapi ~/.hermes/plugins/model-providers/aimlapi
```

pip:

```bash
pip install git+https://github.com/aimlapi/hermes-provider-aimlapi.git
hermes plugins enable aimlapi
```

</details>

## Quick start

1. Run `hermes model` and pick **aimlapi.com**.
2. Paste your API key from [aimlapi.com/app/keys](https://aimlapi.com/app/keys), or follow the prompts to create an account.
3. Choose a model and start chatting.

Requires Hermes Agent 0.22.0 or newer (the [integration guide](https://docs.aimlapi.com/integrations/hermes) recommends 0.23.3+). No separate account or third-party key is needed for the tools.

Prefer environment variables?

```bash
export AIMLAPI_API_KEY=...
hermes --provider aimlapi --model anthropic/claude-sonnet-5
```

## What you get

| Type | Examples of what you can run | Where it works |
|---|---|---|
| Chat and reasoning (1,000+) | GPT, Claude, Gemini, DeepSeek, Qwen, Grok, Kimi | Provider (always on) |
| Image (140+) | Text-to-image, image editing | Via MCP tools |
| Video (200+) | Text-to-video, image-to-video | Via MCP tools |
| Audio (75+) | Text-to-speech, speech-to-text, music | Via MCP tools |
| Embeddings and OCR | Search, RAG, document reading | Via MCP tools |
| Agent Tools | Web search, page scraping, SEO data (Ahrefs, DataForSEO), social data, company data, maps | Via MCP tools |

Counts are from the live catalog as of December 2026 and grow over time. Full list: [aimlapi.com/models](https://aimlapi.com/models).

## Optional: MCP tools

During `hermes model` you can choose to add the AI/ML API MCP server (`https://mcp.aimlapi.com/mcp`). It is **off by default**, is written to `config.yaml` only when you answer `y`, and is added with `trust: untrusted`, so billed calls prompt before running.

Prefer to configure it by hand? Add this to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  aimlapi:
    url: https://mcp.aimlapi.com/mcp
    headers:
      Authorization: Bearer ${AIMLAPI_API_KEY}
    trust: untrusted
```

Manage it with `hermes mcp list`, `hermes mcp test aimlapi` and `hermes mcp remove aimlapi`. With `trust: untrusted`, Hermes asks before every tool call the server does not mark read-only.

With it enabled, your agent can, for example:

| Ask Hermes to... | Tool family |
|---|---|
| "Search the web for the latest news about X" | Web search |
| "Scrape this page and give me the text as Markdown" | Page scraping and extraction |
| "Find keyword ideas for X with volume and difficulty" | SEO data (Ahrefs) |
| "Show backlinks and Domain Rating for example.com" | SEO data (Ahrefs, DataForSEO) |
| "Who are the organic competitors of example.com?" | SEO data (Ahrefs) |
| "Find recent posts about X on Reddit and TikTok" | Social data |
| "Generate an image / short video of ..." | Image and video generation |
| "Transcribe this audio file" | Speech-to-text |
| "What is my balance and usage?" | Account tools (free) |
| "Find the cheapest model that can do X" | Model discovery (free) |

Free tools: `ping`, `account_balance`, `account_usage`, `models_list`, `models_search`, `model_get`, `models_compare`, `models_find_best`, `tools_search`, `tools_inspect`, `tools_run_status`, `job_status`, `job_result`.

## Example prompts

- "Use Claude to review this diff, then ask DeepSeek for a second opinion."
- "Scrape the pricing page at example.com and summarize the plans in a table."
- "Search the web for the top 5 articles about MCP servers and list their key points."
- "Use Ahrefs to find 20 keyword ideas for 'AI agents' with volume and difficulty, then check which sites rank for the top one."
- "Compare the backlink profile and Domain Rating of example.com and competitor.com."
- "Which of your models is cheapest for summarizing a 50-page PDF?"

## This plugin vs. the AI/ML API MCP server

| | This plugin | MCP server ([aimlapi/mcp](https://github.com/aimlapi/mcp)) |
|---|---|---|
| For | Hermes Agent | Claude Code, Gemini CLI, Qwen Code, Qoder, Cursor, Cline and other MCP clients |
| Gives you | AI/ML API as a model provider, guided sign-up, live model picker, and optional setup of the MCP server | Models and Agent Tools as MCP tools, over OAuth or an API key |
| Install | `hermes plugins install aimlapi` | see the MCP repo |

In Hermes you only need this plugin: it can add the MCP server for you.

## Compatibility

- Hermes Agent 0.22.0 or newer (0.23.3+ recommended).
- Python standard library only; no extra packages.
- Linux, macOS and WSL2, wherever Hermes runs.
- CI runs `hermes plugins validate` against Hermes v0.22.5 and `main`.

## Troubleshooting

| Symptom | What to try |
|---|---|
| `aimlapi.com` is missing in `hermes model` | Run `hermes plugins list`; if it is disabled, run `hermes plugins enable aimlapi`, then restart Hermes. |
| Authentication error or 401 | Check `AIMLAPI_API_KEY` in `~/.hermes/.env` and that the key is active at [aimlapi.com/app/keys](https://aimlapi.com/app/keys). |
| Model not found | Pick the model again in `hermes model` (the list is loaded live), or check the id in the [model catalog](https://aimlapi.com/models). |
| MCP tools do not appear | Run `hermes mcp list` and `hermes mcp test aimlapi`; confirm the `mcp_servers.aimlapi` block in `~/.hermes/config.yaml`. |
| Something else | [Open an issue](https://github.com/aimlapi/hermes-provider-aimlapi/issues/new/choose) with your Hermes and plugin versions. Never paste your API key. |

## What the plugin sends where

- **Model requests** (your prompts) go to `api.aimlapi.com` with your
  `AIMLAPI_API_KEY`, like any other provider.
- **The model catalog** is fetched from `api.aimlapi.com` without a key.
- **Guided setup only** talks to `auth.aimlapi.com`, `app.aimlapi.com` and
  `api.aimlapi.com`: your email, the 6-digit code, the top-up amount and the
  auto top-up choice. A new-account checkout is created as an aimlapi.com
  partner checkout carrying the partner id for this integration
  (`part_H9mK4xR7vT2qN8pL5cY3wBfD`, name `hermes-agent`). Payment happens on
  the aimlapi.com / Stripe checkout page in your browser; card details never
  pass through Hermes or this plugin.
- **The optional MCP server** (only after you answer yes, see above) is reached
  at `mcp.aimlapi.com` with `Authorization: Bearer ${AIMLAPI_API_KEY}`, or
  through OAuth when the provider points at a non-aimlapi.com endpoint.
- **Attribution headers are off by default.** With `AIMLAPI_ATTRIBUTION=1`,
  requests to `*.aimlapi.com` also carry `X-AIMLAPI-Source`,
  `X-AIMLAPI-Partner-ID`, `X-AIMLAPI-Integration-Repo` and
  `X-AIMLAPI-Integration-Version`, which credit the traffic to this
  integration in aimlapi.com's partner program. They never go to other hosts.

The plugin has no dependencies beyond the Python standard library, runs no
shell commands, starts no background processes and does not update itself.

## Environment variables

| Variable | Purpose |
|---|---|
| `AIMLAPI_API_KEY` | Your aimlapi.com key (required) |
| `AIMLAPI_ATTRIBUTION` | `1` to send the attribution headers above (off by default) |
| `AIMLAPI_DEBUG` | `1` to print the failing step of the guided setup |
| `AIMLAPI_INVITE_CODE` | Invite code applied to a new account |
| `AIMLAPI_INFERENCE_URL`, `AIMLAPI_AUTH_URL`, `AIMLAPI_APP_URL`, `AIMLAPI_PAY_URL`, `AIMLAPI_VERIFICATION_BASE_URL`, `AIMLAPI_RETURN_URL` | Staging endpoint overrides for aimlapi.com developers; the setup endpoints must be HTTPS on `aimlapi.com` |
| `AIMLAPI_PARTNER_ID` | Overrides the partner id (aimlapi.com developers) |

## Development

```bash
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

`tests/hermes_e2e_setup.py` and `tests/hermes_e2e_mcp.py` drive the `hermes
model` step inside a real Hermes checkout (see the CI workflow for how).

The unit tests run against stub Hermes modules, offline. CI also checks out
Hermes Agent (latest release and `main`), runs
`hermes plugins validate --install-deps aimlapi` and loads the plugin through
real provider discovery (`tests/hermes_smoke.py`).


## Links

- [Hermes integration guide](https://docs.aimlapi.com/integrations/hermes) · [AI/ML API](https://aimlapi.com) · [Model catalog](https://aimlapi.com/models) · [Documentation](https://docs.aimlapi.com) · [Get an API key](https://aimlapi.com/app/keys)
- [MCP server docs](https://docs.aimlapi.com/quickstart/mcp) · [MCP install manifests](https://github.com/aimlapi/mcp)
- [Hermes Agent marketplace](https://hermes-agent.nousresearch.com/marketplace)
- Support: help@aimlapi.com · [Report an issue](https://github.com/aimlapi/hermes-provider-aimlapi/issues/new/choose)

## License

[MIT](https://github.com/aimlapi/hermes-provider-aimlapi/blob/main/LICENSE)
