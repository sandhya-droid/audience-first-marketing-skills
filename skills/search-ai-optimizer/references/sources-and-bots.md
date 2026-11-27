# AI crawlers and sources

Checked 27 November 2026. Check again before changing robots.txt.

| Bot | Owner | Used for |
|---|---|---|
| Googlebot | Google | Search, including its AI features |
| Google-Extended | Google | A robots.txt control for Gemini training and grounding. Does not affect Search |
| OAI-SearchBot | OpenAI | ChatGPT search |
| GPTBot | OpenAI | Model training |
| ChatGPT-User | OpenAI | A user's request. robots.txt may not apply |
| Claude-SearchBot | Anthropic | Search in Claude |
| ClaudeBot | Anthropic | Model training |
| Claude-User | Anthropic | A user's request |
| PerplexityBot | Perplexity | Perplexity search |
| Perplexity-User | Perplexity | A user's request. Generally ignores robots.txt |

Blocking a search or user bot can reduce visibility. Blocking a
training bot is a business and legal choice.

## Sources
- Google AI features guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- OpenAI bots: https://developers.openai.com/api/docs/bots
- Anthropic bots: https://support.claude.com/en/articles/8896518
- Perplexity bots: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- Google search updates: https://developers.google.com/search/updates
- Research: Aggarwal et al., "GEO: Generative Engine Optimization", KDD 2024, https://arxiv.org/abs/2311.09735
