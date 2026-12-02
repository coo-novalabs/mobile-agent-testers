# Cheaper models

Each agent drives a phone or browser by looking at screenshots and deciding what to do next, for about 30 actions. Two abilities of the model decide what a run is worth:

- **Reading images.** Every screenshot reaches the model as an image. A model that reads screenshots poorly misses cut text, hidden buttons and untranslated labels, or reports ones that aren't there. A model with no image input gets a text placeholder instead of the screen: the agent is blind and the run is worthless.
- **Reasoning and tool use.** The agent has to plan, notice that a tap did nothing, try another way, and tell a bug in the app from a quirk of the emulator. A weaker model gives up sooner, repeats itself and reports more false positives.

A cheaper model is a trade: fewer reliable findings per run and sometimes more retries. Open the screenshots before filing issues.

## 1. Free option: OpenRouter

The project already supports Anthropic-compatible APIs, so you do not need to pay for Claude or change the agent code.

1. Create a free account and API key at [OpenRouter](https://openrouter.ai/).
2. Add the key to your repository as the GitHub Actions secret `LLM_API_KEY`. If you run `bash setup.sh`, choose option **3** (Anthropic-compatible API) and enter the key when prompted. Never put the key in workflow inputs or commit it.
3. Use OpenRouter's free-model router. It chooses from currently available free models and filters for features required by the request, including image understanding and tool calling.

For a single website browser tester, run:

```bash
gh workflow run agent-testers.yml \
  -f android_personas=none -f ios_personas=none \
  -f web_personas=tom -f web_url=https://lumio-beta.netlify.app \
  -f llm_base_url=https://openrouter.ai/api -f model=openrouter/free
```

OpenRouter currently lists this router at $0 model pricing and supports text and image inputs. Its free-model quota is limited (currently 20 requests/minute and 50 requests/day for accounts that have not purchased credits); free availability and limits can change. A long agent session may hit the daily cap, so start with one web persona and check the run before attempting more. The free router may select different models between runs, so quality can vary.

## 2. Claude Haiku: lower-cost paid option

Run with `-f model=haiku`. Nothing else changes: same tools, same screenshots, same Claude subscription or API key. Haiku costs less than Sonnet, but this still uses Claude access and is not a free API tier.

## 3. Other Anthropic-compatible APIs

Claude Code can talk to any API that speaks Anthropic's Messages format. Add the provider key as `LLM_API_KEY`, then set `llm_base_url` and `model` to the provider's documented values.

| Provider | `llm_base_url` | Image input |
|---|---|---|
| FreeLLMAPI | Your server's Anthropic base URL (origin, without `/v1`) | Supports image input and tool use; map a Claude family on its Keys → Anthropic page and use a model id such as `claude-sonnet-4-5` |
| OpenRouter | `https://openrouter.ai/api` | Pick a vision-capable model; `openrouter/free` routes to free models that support image input and tools |
| DeepSeek | `https://api.deepseek.com/anthropic` | Depends on the model |
| Moonshot (Kimi) | `https://api.moonshot.ai/anthropic` | Check the model you pick |
| Z.ai (GLM) | `https://api.z.ai/api/anthropic` | Check the model you pick |
| MiniMax | `https://api.minimax.io/anthropic` | Some models only |
| Alibaba Cloud (Qwen) | `https://dashscope-intl.aliyuncs.com/apps/anthropic` | Check the model you pick |

Model names, prices, free quotas and image support change often. Check the provider's current documentation before running tests.

With `llm_base_url` set, [scripts/llm_env.sh](../scripts/llm_env.sh) sends the agent's requests to that URL with the `LLM_API_KEY` secret, uses the selected model for Claude Code's background requests too, and leaves Claude subscription/API secrets out of that run. The key is not printed in the logs.

## 4. Spend less with any model

- Run one persona first; add more only after checking its screenshots and report.
- Keep the exploration brief focused on the routes and interactions you want inspected.
- Prefer the web-only workflow for responsive-site reviews; it avoids building Android and iOS apps.
- The summary calls no model by default. With `SUMMARY_GROUPING=1` it groups duplicates with your local `claude` CLI, and `SUMMARY_MODEL=haiku` makes that call cheaper.
