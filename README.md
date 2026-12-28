# Awesome AI Search Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, standards, guides and research for getting a website found, read and cited by AI assistants and answer engines: ChatGPT search, Perplexity, Google AI Overviews and AI Mode, Bing Copilot and Claude.

Getting cited by an AI assistant depends on whether its crawlers can reach your pages, whether the content can be read without running scripts, and whether the page is a source worth quoting. This list collects the official documentation from the providers, the standards and open-source tooling around crawler access and agent-readable content, tools that monitor AI citations, ways to measure AI referral traffic, and the research on how generative engines choose sources. Every link was checked when the list was written; descriptions follow what each page says.

**Maintained by [LaunchApp](https://github.com/launchapp-dev).** Contributions welcome — see [contributing.md](contributing.md).

---

## Contents

- [Official Documentation: OpenAI and ChatGPT](#official-documentation-openai-and-chatgpt)
- [Official Documentation: Google](#official-documentation-google)
- [Official Documentation: Anthropic, Perplexity, Microsoft and Others](#official-documentation-anthropic-perplexity-microsoft-and-others)
- [AI Crawler Access: robots.txt, User Agents and Verification](#ai-crawler-access-robotstxt-user-agents-and-verification)
- [llms.txt and Related Standards](#llmstxt-and-related-standards)
- [Markdown and Agent-Readable Delivery](#markdown-and-agent-readable-delivery)
- [Structured Data](#structured-data)
- [AI Citation and Brand Mention Monitoring](#ai-citation-and-brand-mention-monitoring)
- [Analytics for AI Referral Traffic and Crawler Activity](#analytics-for-ai-referral-traffic-and-crawler-activity)
- [Testing and Audit Tools](#testing-and-audit-tools)
- [Research Papers and Studies](#research-papers-and-studies)
- [Guides and Analysis](#guides-and-analysis)
- [Related Lists](#related-lists)

---

## Legend

- 🟢 Open source
- 💰 Paid / commercial
- 🆓 Free tier available
- 🏠 Self-hostable
- ⭐ Editor's pick

---

## Official Documentation: OpenAI and ChatGPT

What OpenAI says about its crawlers and how ChatGPT search works.

- [ChatGPT search help article](https://help.openai.com/en/articles/9237897-chatgpt-search) ⭐ — OpenAI's help page on how ChatGPT searches the web, cites sources and uses location information.
- [Introducing ChatGPT search](https://openai.com/index/introducing-chatgpt-search/) — OpenAI's announcement of ChatGPT search, describing answers with links to relevant web sources.
- [OpenAI crawler overview](https://developers.openai.com/api/docs/bots) ⭐ — Lists OAI-SearchBot, GPTBot, ChatGPT-User and OAI-AdsBot with the purpose of each and whether robots.txt and published IP lists apply.
- [OpenAI published IP ranges (OAI-SearchBot)](https://openai.com/searchbot.json) — JSON list of IP prefixes for OAI-SearchBot, for verifying requests and allowing them through a firewall.

## Official Documentation: Google

How Google Search, AI Overviews and AI Mode use content, and how its crawlers behave.

- [Google crawler (user agent) overview](https://developers.google.com/crawling/docs/crawlers-fetchers/overview-google-crawlers) — Google's reference to its crawlers, fetchers and user agents.
- [Google robots meta tag and X-Robots-Tag specification](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) — Reference for nosnippet, max-snippet, noindex and related controls over how content appears in Search.
- [Google robots.txt introduction and guide](https://developers.google.com/search/docs/crawling-indexing/robots/intro) — Google's introduction to robots.txt: what it does and how Google reads it.
- [Google Search Console](https://search.google.com/search-console/about) — Google's free tool for monitoring Search performance. Google's AI guide says AI feature traffic is reported in its Generative AI performance and Insights reports.
- [Google user-triggered fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) — Documents fetchers that run when a user triggers a fetch.
- [Google's common crawlers and user agents](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) — Lists Google's common crawlers, including Googlebot and the user agent tokens used in robots.txt.
- [Google: Guide to optimizing for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) ⭐ — Google's guide for AI Overviews and AI Mode. It says no special markup or new machine-readable files are needed, and that llms.txt is not used by Google Search.
- [Google: Top ways to ensure your content performs well in AI experiences](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search) — Search Central blog post from May 21, 2025 on accessibility to Googlebot, preview controls, consistent structured data and measuring overall value; the page flags itself as possibly outdated.
- [Verify requests from Google crawlers and fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/verify-google-requests) — How to confirm that a request claiming to be from Google really is.

## Official Documentation: Anthropic, Perplexity, Microsoft and Others

Crawler and source-selection documentation from other AI search providers.

- [Anthropic crawler IP ranges](https://claude.com/crawling/bots.json) — JSON list of IP prefixes that the Anthropic help page points to for verifying its crawlers.
- [Anthropic: Does Anthropic crawl data from the web?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) ⭐ — Describes ClaudeBot, Claude-User and Claude-SearchBot, how to block each in robots.txt, and why blocking by IP address may stop robots.txt being read.
- [Bing verify Bingbot tool](https://www.bing.com/toolbox/verify-bingbot) — Microsoft tool for checking whether an IP address belongs to Bingbot.
- [Bing Webmaster Tools](https://www.bing.com/webmasters/about) — Microsoft's webmaster console for Bing, where the AI Performance report is shown.
- [Bing: Introducing AI Performance in Bing Webmaster Tools](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/) ⭐ — Announces a public preview report showing when a site is cited in answers across Microsoft Copilot, Bing AI-generated summaries and select partner integrations.
- [Bingbot IP ranges](https://www.bing.com/toolbox/bingbot.json) — JSON list of IP prefixes used by Bingbot.
- [Claude API web search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool) — API documentation for the web search tool: citations are always enabled and allowed or blocked domain lists can be set.
- [Common Crawl CCBot](https://commoncrawl.org/ccbot) — Common Crawl's description of CCBot, its Nutch-based crawler, whose open dataset is widely reused.
- [IndexNow](https://www.indexnow.org/) — Protocol for telling participating search engines about new, changed or deleted URLs.
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) ⭐ — Describes PerplexityBot (search indexing, not foundation model training) and Perplexity-User (user-requested visits, which generally ignores robots.txt), with published IP ranges.

## AI Crawler Access: robots.txt, User Agents and Verification

Controlling and verifying which bots reach your content.

- [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) 🟢 — Community list of AI agents and robots with ready-made robots.txt output for blocking them.
- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) — Cloudflare docs for monitoring and controlling how AI services access website content.
- [Cloudflare Web Bot Auth](https://developers.cloudflare.com/bots/concepts/bot/verified-bots/web-bot-auth/) — Docs on verifying bot identity using cryptographic HTTP message signatures.
- [Content Signals](https://contentsignals.org/) — Guide to the IETF's proposed AI Preferences (aipref) vocabulary for publishers to express how automated systems may use content.
- [Google robots.txt parser](https://github.com/google/robotstxt) 🟢 — Google's robots.txt parser and matcher as a C++ library.
- [IETF AI Preferences working group](https://datatracker.ietf.org/wg/aipref/about/) — The IETF working group standardizing vocabulary and attachment mechanisms for expressing preferences about AI use of content.
- [Known Agents (formerly Dark Visitors)](https://knownagents.com/) — Directory of bots and AI agents with robots.txt generation and agent analytics.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — The IETF standard that specifies robots.txt.
- [Web Bot Auth reference implementation](https://github.com/cloudflare/web-bot-auth) 🟢 — Cloudflare's libraries for signing and verifying HTTP requests from automated agents.

## llms.txt and Related Standards

Proposals and protocols that tell AI systems how to use a site.

- [AGENTS.md](https://agents.md/) — Open format for guiding coding agents, described as a README for agents.
- [Anthropic documentation llms.txt](https://platform.claude.com/llms.txt) — A real-world llms.txt file: Anthropic's developer documentation index.
- [llms-txt (AnswerDotAI)](https://github.com/AnswerDotAI/llms-txt) 🟢 — Repository for the /llms.txt proposal, with tooling and the specification source.
- [llms-txt-hub](https://github.com/thedaviddias/llms-txt-hub) — Community directory of AI-ready documentation and tools implementing the proposed llms.txt standard.
- [llms.txt directory (llmstxt.site)](https://llmstxt.site/) — Directory of llms.txt files from products and services.
- [mcpdoc](https://github.com/langchain-ai/mcpdoc) 🟢 — MCP server that exposes llms.txt files to IDEs and agents for development use.
- [NLWeb](https://github.com/nlweb-ai/NLWeb) 🟢 — Reference implementation of NLWeb, a way to add natural-language interfaces to websites.
- [The /llms.txt file (llmstxt.org)](https://llmstxt.org/) ⭐ — The proposal to publish an /llms.txt file that helps agents use a website, with the format specification.
- [vitepress-plugin-llms](https://github.com/okineadev/vitepress-plugin-llms) 🟢 — VitePress plugin for generating LLM-friendly documentation.
- [WebMCP](https://github.com/webmachinelearning/webmcp) — Proposal for web apps to expose functionality as tools that AI agents can call, developed in the W3C Web Machine Learning community.

## Markdown and Agent-Readable Delivery

Serving clean text, Markdown or extracted content to AI systems.

- [Cloudflare Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/) — Converts HTML to Markdown at the edge when a client sends Accept: text/markdown; the page lists Pro, Business and Enterprise plans.
- [Jina Reader](https://github.com/jina-ai/reader) — Converts a URL to LLM-friendly input via an r.jina.ai prefix.
- [Mozilla Readability](https://github.com/mozilla/readability) 🟢 — Standalone version of the library used to extract readable article content.
- [Trafilatura](https://github.com/adbar/trafilatura) 🟢 — Python and command-line tool to extract text and metadata from the web, with Markdown output.
- [Turndown](https://github.com/mixmark-io/turndown) 🟢 — HTML to Markdown converter written in JavaScript.

## Structured Data

Schema.org markup and the tooling around it.

- [Google: General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) — Google's policies for structured data markup.
- [Google: Intro to structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) — How structured data markup works with Google Search.
- [Google: Structured data gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) — Catalog of structured data types Google Search supports.
- [Schema Markup Validator](https://validator.schema.org/) — Schema.org's validator for structured data on a URL or snippet.
- [schema-dts](https://github.com/google/schema-dts) 🟢 — JSON-LD TypeScript types for the Schema.org vocabulary.
- [Schema.org](https://schema.org/) — The shared vocabulary for structured data on web pages.

## AI Citation and Brand Mention Monitoring

Tools that track whether and how a brand or site appears in AI answers.

- [Ahrefs Brand Radar](https://ahrefs.com/brand-radar) 💰 — Ahrefs feature for tracking AI visibility across prompts from several AI tools, with the option to add your own prompts.
- [AI Visibility Tracker](https://ai-visibility.richexplorer.com/) 💰 — Mac and Windows desktop app that sends your prompts to ChatGPT, Perplexity, Claude, Gemini and Grok through their APIs with your own keys and reports which answers name or cite your brand; $29 one-time licence, with provider API usage billed separately.
- [AthenaHQ](https://www.athenahq.ai/) 💰 — Commercial AEO and GEO platform for visibility in AI answers.
- [Bing Copilot AI Answers API](https://apify.com/johnvc/bing-copilot-api) 💰 🆓 — Unofficial API on Apify that returns the answer Microsoft Copilot gives in Bing for a query, with its cited sources and brand mentions, as JSON, so a team can check which pages and brands Copilot cites.
- [elmo](https://github.com/elmohq/elmo) 🟢 🏠 — Open-source, self-hostable platform tracking how ChatGPT, Claude, Perplexity, Gemini, Copilot, Grok and Google AI Overviews mention and cite a brand.
- [geo-aeo-tracker](https://github.com/danishashko/geo-aeo-tracker) 🟢 🏠 — Self-hosted AI visibility tracker with an MCP server and CLI for ChatGPT, Perplexity, Gemini and Google AI Mode.
- [Google AI Overview API](https://apify.com/johnvc/Google-AI-Overview-API) 💰 🆓 — Unofficial API on Apify that returns the AI Overview Google shows for a query, with its cited sources, as JSON, so a team can check which pages and brands the overview cites.
- [Limelit Open](https://github.com/limelit-co/open) 🟢 🏠 — Self-hosted AI visibility tracking in one Go binary with SQLite, MCP support and bring-your-own API keys.
- [LLMrefs](https://llmrefs.com/) 💰 — Tracks brand visibility, rank and citations across ChatGPT, AI Overviews, Perplexity, Claude, Gemini and other answer engines.
- [MaxGrowth Free AI Visibility Test](https://maxgrowth.ai/en/research/ai-visibility-test.html) 🆓 💰 — Runs five buyer questions across six AI assistants (ChatGPT, Perplexity, Gemini, Qwen, Doubao and DeepSeek) without sign-up to show brand mentions, peers and cited sources; vendor-run by MaxGrowth with paid ongoing monitoring.
- [Nolyn AI Visibility Checker](https://www.nolyn.ai/tools/ai-visibility-checker) 🆓 — Runs eight buyer questions across four AI search surfaces and reports brand mention share alongside the domains cited in the answers.
- [OtterlyAI](https://otterly.ai/) 💰 — AI search monitoring for ChatGPT, Google AI Overviews, AI Mode, Gemini, Claude and other engines.
- [Peec AI](https://peec.ai/) 💰 — AI search platform that helps marketing teams see how their brands are discovered and represented.
- [Profound](https://www.tryprofound.com/) 💰 — AI marketing platform for seeing what customers ask AI and measuring results.
- [Scrunch](https://scrunch.com/) 💰 — Monitors brand presence in AI search and delivers content directly to AI agents.
- [Semrush AI Visibility](https://www.semrush.com/ai-seo/) 💰 — Semrush's tracker for AI mentions across ChatGPT, Google AI and other AI platforms.

## Analytics for AI Referral Traffic and Crawler Activity

Measuring visits that come from AI assistants and how AI bots crawl your site.

- [GEOInflow](https://github.com/yaojingang/GEOInflow) 🟢 🏠 — Self-hosted web and AI crawler analytics tracking visitors, AI search referrals, crawl logs and conversions.
- [Google Analytics adds an AI assistant default channel group (Search Engine Journal)](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/) — Report that Google Analytics now separates recognized chatbot referrers such as ChatGPT and Gemini from Referral traffic.
- [Matomo: AI chatbot tracking with Cloudflare or CloudFront](https://matomo.org/faq/install-ai-chatbot-tracking/) — Setup FAQ for tracking AI chatbot activity through a CDN.
- [Matomo: What are AI Assistants](https://matomo.org/faq/reports/what-are-ai-assistants-in-matomo/) — Explains Matomo's AI Assistants acquisition report and how to read it.
- [Microsoft Clarity: AI Bot Activity](https://clarity.microsoft.com/blog/ai-bot-activity-in-clarity/) — Clarity feature that shows how AI crawlers and bots access a site using server-side data.
- [Microsoft Clarity: robots.txt violations](https://clarity.microsoft.com/blog/robots-txt-violations-in-bot-analytics) — Bot analytics view that shows bots requesting URLs disallowed in robots.txt.
- [Microsoft Clarity: Scrape-to-referral insights](https://clarity.microsoft.com/blog/scrape-to-referral-insights/) — Compares AI crawling of a site with the visits that follow.

## Testing and Audit Tools

Check whether your pages can be fetched, parsed and understood.

- [Broadcastwell AI crawler access checker](https://app.broadcastwell.com/tools/ai-access-checker) 🆓 — Tests one page for AI crawlers: robots.txt rules, robots meta tags, the HTTP answer, and the text in the raw HTML.
- [Is Your Site Agent-Ready?](https://isitagentready.com/) — Scans a site across five categories (Discoverability, Content Accessibility, Bot Access Control, Protocol Discovery, Commerce) for agent-readiness.
- [Launchapp website check](https://launchapp.dev/website-check) 🆓 — LaunchApp's free tool that fetches one page the way a crawler would and checks whether AI crawlers are allowed, llms.txt exists, content is in the HTML before JavaScript, plus SEO and security-header basics. No account needed.
- [Lighthouse](https://github.com/GoogleChrome/lighthouse) 🟢 — Automated auditing of performance, accessibility and best practices for web pages.
- [Orkas SEO/GEO Agent](https://orkas.ai/agents/seo-geo-agent/) — Built-in Orkas desktop agent that audits indexing blockers, structured data and answer-engine citation readiness, then prioritizes findings by impact, evidence and effort.
- [Rich Results Test](https://search.google.com/test/rich-results) — Google's tool to test whether a page's structured data is eligible for rich results.
- [seo-mcp](https://github.com/CancelYourSaas/seo-mcp) 🟢 🆓 🏠 — An MCP server that scores a site's AI-search readiness (AI crawler access, JS-only content, structured data, llms.txt) and runs live AI-visibility checks to see whether a site is cited for a prompt and who is cited instead.

## Research Papers and Studies

Peer-reviewed and preprint work on generative search, citation and source selection.

- [AI Search Has a Citation Problem (Columbia Journalism Review)](https://www.cjr.org/tow_center/we-compared-eight-ai-search-engines-theyre-all-bad-at-citing-news.php) — Tow Center comparison of eight AI search engines on citing news.
- [AutoGEO](https://github.com/cxcscmu/AutoGEO) 🟢 — Code for an ICLR 2026 framework that learns generative engine preferences and rewrites web content accordingly.
- [Enabling Large Language Models to Generate Text with Citations (ALCE)](https://arxiv.org/abs/2305.14627) — Introduces ALCE, a benchmark for automatically evaluating LLM citation generation.
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) — Human audit of Bing Chat, NeevaAI, perplexity.ai and YouChat for citation recall and precision.
- [Generative Engine Optimization: How to Dominate AI Search](https://arxiv.org/abs/2509.08919) — Comparative analysis of AI search and Google web search from controlled experiments across verticals, languages and paraphrases.
- [GEO code and GEO-bench](https://github.com/GEO-optim/GEO) 🟢 — Code and benchmark links for the GEO paper.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) ⭐ — The paper that formalizes generative engines and Generative Engine Optimization, introduced alongside a benchmark.
- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) — Shows that adding a strategic text sequence to a product page can raise the chance an LLM lists it first.
- [News Source Citing Patterns in AI Search Systems](https://arxiv.org/abs/2507.05301) — Analysis of over 366,000 citations from OpenAI, Perplexity and Google models on the AI Search Arena, of which 9% referenced news.
- [Ranking Manipulation for Conversational Search Engines](https://arxiv.org/abs/2406.03589) — Investigates how prompt injections change the ranking of sources referenced by conversational search engines.
- [Search Arena: Analyzing Search-Augmented LLMs](https://arxiv.org/abs/2506.05334) — Crowd-sourced dataset of over 24,000 paired multi-turn interactions with search-augmented LLMs.

## Guides and Analysis

Practical write-ups from practitioners and vendors.

- [Cloudflare Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/) — Cloudflare's post introducing Content Signals, a way to state in robots.txt how content may be used.
- [Cloudflare: The crawl-to-click gap](https://blog.cloudflare.com/crawlers-click-ai-bots-training/) — Cloudflare data on AI bot crawling, training share and referrals back to publishers.
- [How to rank in ChatGPT search (Launchapp)](https://launchapp.dev/guides/how-to-rank-in-chatgpt-search) — LaunchApp's guide summarizing what OpenAI documents about ChatGPT search, an eligibility checklist, and how to write citable pages. Maintainer's own resource.
- [Vercel: How we're adapting SEO for LLMs and AI search](https://vercel.com/blog/how-were-adapting-seo-for-llms-and-ai-search) — Vercel's account of changing its SEO approach for LLM visibility.
- [Which websites AI answers use when people ask what to buy (BestAffiliatePrograms.cc)](https://bestaffiliateprograms.cc/data/ai-answer-sources) 🆓 — Vendor study that asked Perplexity's answer engine for the best product of 322 kinds and counts the websites its answers used, with the most used per field and the method; the full lists are sold.

## Related Lists

- [launchapp-dev/awesome-ai-adoption](https://github.com/launchapp-dev/awesome-ai-adoption) — Readiness frameworks, policies, governance and research for businesses starting with AI.
- [launchapp-dev/awesome-ai-team-training](https://github.com/launchapp-dev/awesome-ai-team-training) — Courses, prompt guides and AI literacy material for training non-engineering staff.
- [launchapp-dev/awesome-mcp-business](https://github.com/launchapp-dev/awesome-mcp-business) — MCP servers that connect AI assistants to CRMs, accounting, helpdesks and other business software.
- [launchapp-dev/awesome-ai-coding-tools](https://github.com/launchapp-dev/awesome-ai-coding-tools) — AI tools for developers: editors, agents, code review and MCP servers.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) — The index of awesome lists.
- [amplifying-ai/awesome-generative-engine-optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization) — Guides, tools and research on Generative Engine Optimization.
- [luka2chat/awesome-geo](https://github.com/luka2chat/awesome-geo) — Resources for optimizing content for AI search engines.
- [DavidHuji/Awesome-GEO](https://github.com/DavidHuji/Awesome-GEO) — Research-focused list on Generative Engine Optimization.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — MCP servers, for agent-facing integrations.

---

## Contributing

Know a resource we missed? Open a PR. See [contributing.md](contributing.md) for inclusion criteria — we prioritize primary sources, tools that ship, and entries a reader can verify on the linked page.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [LaunchApp](https://github.com/launchapp-dev) has waived all copyright and related or neighboring rights to this work.


---

Built and maintained by [Launchapp](https://launchapp.dev), a founder-led AI and software engineering company. We train AI, build with AI, and train teams to use it. Need help [getting your site found and cited by AI assistants](https://launchapp.dev/services/seo-ai-visibility)? [Talk to the founders](https://launchapp.dev/contact).
