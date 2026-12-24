# J.Nicolas

My agent could find the right person at a company and write them an email. It needed my permission to spend $0.0004 to send it.

## What I'm building

I’m building [OneShot](https://oneshotagent.com) so an agent can spend within a budget, get the work done and show you the receipt.

- [TypeScript SDK](https://github.com/oneshot-agent/sdk) lets an agent pay for individual calls, from sending a message to running code.
- [Agent skills](https://github.com/oneshot-agent/agent-skills) teach coding agents how to use OneShot.
- [OneShot GTM](https://github.com/oneshot-agent/oneshot-gtm) helps founders find and contact prospective customers from the terminal or a local dashboard.

## What I'm thinking about

[The Market for Souls](https://legendjerry.com/the-market-for-souls/) · How many times do I have to pay you to do your job before I know how to do your job?

[I Gave My Agent a Wallet](https://legendjerry.com/i-gave-the-agent-a-wallet/) · What happened when I let the agent pay its own bills.

[The Great SaaS Delusion](https://legendjerry.com/the-great-saas-delusion/) · In 2025 I gave AI twelve to eighteen months to go from assistant to operator.

[You Can’t Predict Shit](https://legendjerry.com/you-cant-predict-shit/) · My opinion of forecasters in 2012.

[More essays](https://legendjerry.com/) · [Subscribe on Substack](https://lgnd.substack.com/subscribe) · [X](https://x.com/nclsjrry) · [LinkedIn](https://linkedin.com/in/legendjerry)

<details>
<summary><strong>Previous experiments</strong></summary>

I founded [Freway](https://freway.ai), where Janine helps shoppers complete a purchase at checkout. I also built [SoulHunt](https://soulhunt.ai) to explore how much of a person’s judgment an agent can learn.

- **[dev-runner](https://github.com/oneshot-agent/oneshot-gtm/pulls?q=is%3Apr+is%3Amerged+head%3Aai%2Fgtm)** takes a GitHub issue through implementation, review and CI in a separate worktree.

Previously: consumer products past 500K users (Butter.us, Video.io), ML & data @ Erste Group ($300B+ assets), PM @ Cloudflare, earlier @ PayPal.

`TypeScript` · `Python` · `LLM agents` · `model training / fine-tuning` · `x402 / on-chain` · `MCP`

### 商 OneShot — the agent commerce stack
The action layer that lets AI agents pay for and run real-world tasks via x402 (USDC on Base).

- **[OneShot core](https://oneshotagent.com)** — 35+ tools across MCP + REST: email, SMS, voice, research, enrichment, commerce, browser automation, signed receipts. x402 payment middleware (`@x402/evm`), Coinbase CDP agent wallets, Virtuals ACP marketplace protocol, EVM + TON, self-built compute sandboxes. Nx/Bun monorepo on Drizzle + Cloud SQL, OpenRouter multi-LLM (Claude Opus 4 + Gemini 3).
- **[oneshot-sdk](https://github.com/oneshot-agent/sdk)** — `@oneshot-agent/sdk`, the TypeScript SDK with built-in x402 payments (ethers.js). _(open source)_
- **[oneshot-gtm](https://github.com/oneshot-agent/oneshot-gtm)** — terminal CLI (Commander) + local React 19 dashboard (TanStack, Tailwind 4); Turbo/Bun monorepo. A pay-per-result GTM agent for technical founders. _(open source)_
- **[agent-skills](https://github.com/oneshot-agent/agent-skills)** — teach 70+ coding agents (Claude Code, Cursor, Codex) to use OneShot. _(open source)_

### 話 Freebot — customer-service & outbound AI
Voice/SMS/email agents that handle support and outbound for businesses.

- **[Freebot](https://freebot.ai)** — core platform (Remix, Supabase, Stripe, FreeSWITCH, Deepgram voice + OpenAI GPT-4o, LangChain, Typesense).
- **[Freebot Outbound](https://app.freebot.ai)** — outbound across email/SMS/voice (FreeSWITCH + Deepgram + OpenAI, LangChain/LangSmith).
- **[Freebot Tasks](https://task-manager.freebot.ai)** — Bun task-runner backend on Supabase with Docker deploy.
- **[Freebot Ads](https://freebot.ai)** — automated Google Ads campaign creation/management (Python, Google Ads API, BigQuery).
- **[Freebot for Business](https://app.freebot.ai)** — Firebase + FreeSWITCH business edition with customer portals.
- **[FreeShop](https://freeshop.ai)** — AI-avatar live-shopping: photorealistic lip-sync (ByteDance LatentSync 1.6) + ElevenLabs / Google Cloud TTS on NVIDIA L4 GPU. FastAPI + HLS, three-tier Cloud Run + Compute Engine.
- **[FreeButter Agents](https://freebutter.ai)** — multi-agent framework (Python, 8-provider LLM via LangChain, Docker-SSH-isolated tool execution, Sentence-Transformers memory).

### 品 Products & consumer apps
- **[Freway](https://freway.ai)** — conversational-commerce site & agent (Next.js 15 / React 19).
- **[Based Mini Apps](https://basedminiapps.xyz)** — Bun + Nx monorepo of Base mini-apps (Drizzle ORM, Docker).
- **[Blabla](https://blablalanguage.ai)** — language-learning iOS app (native Swift, UIKit + AVFoundation).
- **[1message](https://1message.app)** — unified messaging experiment.

### 払 Payments & Network Token Orchestration
- **[NTO Optimizer](https://ntooptimizer.com)** — network-token routing optimizer; Shopify embedded app (App Bridge + web-pixels) + orchestrator backend with payment-recovery logic (Drizzle, Nx).
- **[NTO Synthetic Data](https://synthetic.ntooptimizer.com)** — synthetic transaction generator for routing research (5 merchant archetypes, BigQuery, Terraform/GCP).
- **[Merchant Enrichment](https://merchants.ntooptimizer.com)** — Apollo/Shopify lead enrichment pipeline (Python, BigQuery, SendGrid).

### 脳 AI tooling
- **[Brain](https://nclsjrry.com)** — a knowledge base an LLM maintains: it compiles Apple Notes and Google Docs into a linked Markdown wiki in Obsidian, then drafts posts, scripts and images from it (Bun; Gemini 3 Pro for images).
- **[LegendJerry Video](https://legendjerry.com)** — portrait → vertical lip-synced music-video pipeline (Fal AI: OmniHuman 1.5 + VEED Fabric 1.0; Veo 3.1; Gemini 2.5 Flash image editing).
- **[Real Podcast](https://realpodcast.app)** — open NotebookLM-style podcast generator from documents (Fireworks Llama 3.1 405B + Bark/MeloTTS, Gradio).
- **[Theme Generator](https://generatethemes.com)** — LLM theme generator from Reddit (Claude via OpenRouter), evaluated + stored in Chroma.
- **[Situations Rank](https://situations.app)** — Flask service ranking situational content (Firestore, Cloud Run).

### 球 European Handball Federation (client work)
SSO, auth, fan engagement, and data migrations for the EHF ecosystem.

- **[EHF SSO](https://sso.eurohandball.com)** — production OIDC provider (Next.js 15, Prisma, NextAuth, tRPC, node-oidc-provider).
- **[EHF Auth](https://auth.eurohandball.com)** — Authentik OIDC identity infra (Docker, Postgres, Redis).
- **[EHF Fan Engagement](https://eurohandball.com)** — fan-engagement platform (Laravel 8, PostHog).
- **[EHF Bot](https://bot.eurohandball.com)** — document-aware chatbot (Remix, Pinecone, OpenAI).
- **[EHF AI Chatbot](https://chat.eurohandball.com)** — multi-LLM RAG chatbot (Next.js 15, Vercel AI SDK + LangChain, Pinecone, Drizzle).
- **[EHF TV](https://ehftv.com)** — HLS streaming API client over the VideoFlow API (50K+ handball videos).
- **[IDCS → Authentik migration](https://eurohandball.com)** — Oracle IDCS → Authentik ETL (308K users migrated), plus Eloqua/Iubenda consent (11.7M+ subjects) and PhotoShelter integration.
- **[Login load-test suite](https://eurohandball.com)** — Playwright load tests for eurohandball.com login.

### 集 Scrapers & automation
- **[Crexi Scraper](https://crexi-scrape.app)** — Crexi real-estate scraper (Selenium + Playwright dual-engine) → BigQuery.
- **[Maps Lead Scraper](https://maps-leads.app)** — landscaping-lead scraper enriched with Gemini + OpenWeatherMap (Supabase).
- **[Review Scraper](https://review-scraper.app)** — multi-source review scraper + scikit-learn TF-IDF theme extraction + OpenRouter article generation.
- **[LinkedIn Auto-Apply](https://autoapply.app)** — LinkedIn auto-apply bot (Selenium + LangChain/GPT-4o, AI resume builder).
- **[Browser Job Agent](https://browser-jobs.app)** — Gradio UI for browser agents (browser-use + LangGraph, 6-provider LLM, MCP adapters, persistent sessions).
- **[Phone Verification](https://phone-verify.app)** — verifies org phone numbers with Google GenAI web-search grounding → Supabase (Cloud Run + Scheduler).

### 基 Models, infra & research
Models I've trained, plus the serving and infra around them.

- **[GPT from scratch](https://colab.research.google.com/drive/10tVTAmNDq1XMiBPH7Tg7eNIOdBJn189F)** — a transformer implemented and trained end-to-end in raw PyTorch: multi-head self-attention, residual blocks, custom training loop. _(private notebook)_
- **[DistilBERT classifier ensemble](https://colab.research.google.com/drive/1oWLmGByKqFuMpD9iyRM3kpbRD27jjvmS)** — fine-tuned via HuggingFace Trainer into a 4-model majority-vote ensemble, with a BigQuery-backed labeling + disagreement pipeline. _(private notebook)_
- **[Llama-2-7B fine-tuning](https://colab.research.google.com/drive/1wIBMCL9qzjxkO43q6K8BOSTBtY-Ot1R-)** — full fine-tuning pipeline (HF Trainer, mixed precision, gradient accumulation, custom structural tokens). _(private notebook)_
- **[vLLM serving](https://colab.research.google.com/drive/1S5Ff9xN2sH95iV-8HsYojTN1MZZqgAyZ)** — self-hosted vLLM (Llama-3-8B-Instruct) on a V100 GPU driving production prompt generation. _(private notebook)_
- **[Typesense HA](https://github.com/tormine/typesense)** — high-availability Typesense cluster (StatefulSet) on GKE (Docker + Cloud Build).
- **[LiteLLM Proxy](https://github.com/tormine/litellm)** — proxy routing Claude/Gemini for Cursor (OpenRouter / Vertex AI, ngrok).
- **[iOS Location Spoofer](https://github.com/tormine/ios-location-spoofer)** — no-jailbreak iOS location spoofing via on-device VPN (Swift NetworkExtension) + Go `goproxy` MITM (protobuf).
- **[macOS Keylogger PoC](https://github.com/tormine/keylogger)** — CGEventTap keylogger for security research (C / Carbon).

### 芸 Music & creative
Before software I worked in music, direction, and film — the thread behind the lyrics models, the AI music-video pipeline, and the LegendJerry handle. Reel on [Vimeo](https://vimeo.com/315299303) · music on [SoundCloud](https://soundcloud.com/legendjerry) · more at [legendjerry.com](https://legendjerry.com).

> Many of these are private, research-only, or not yet live.

</details>
