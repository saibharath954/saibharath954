# Sai Bharath Pediredla

**AI and backend engineer in Hyderabad, building production LLM agents and multi-tenant systems at Aznt AI.** I architected a WhatsApp AI agent platform that reached 20+ paying businesses and 10,000+ conversations a month, and I now lead engineering on Reznt, an AI sales agent for WhatsApp, Instagram and Messenger. Architecture and case studies: **[sai-bharath.vercel.app](https://sai-bharath.vercel.app)**.

### Production work (private repos)

| Project | What it is | What I built |
|---|---|---|
| **LamaBots** | Multi-tenant WhatsApp AI agent platform | The architecture and first version from scratch. RAG on Redis vector search, fallback across LLM providers, WhatsApp sessions that survive redeploys, Razorpay billing on idempotent webhooks, and a flow engine that runs scripted journeys with no model calls. |
| **Reznt** | AI sales agent for WhatsApp, Instagram and Messenger | Lead engineer. The chat flow builder (scripted steps make no model call), the setup assistant, bulk campaigns on durable workflows, a wallet ledger that cannot be overdrawn, payment and link guards, lead events to Meta, the ad campaign report and the AI ad designer. |
| **VDIAL** | Telugu/English home-services app, [live on Google Play](https://play.google.com/store/apps/details?id=com.vardhantechnologies.vdial) | Built end to end: Expo app, Next.js console, Fastify API. 60 simultaneous bookings against five-slot windows: exact capacity, zero double-bookings. |
| **Droptor** | Flutter medication app on Bluetooth beacons, [live on Google Play](https://play.google.com/store/apps/details?id=com.droptor.app) | On a team: pairing stability, background sync, encrypted storage, and the redesign that took it to production. |
| **BotFlow** | SaaS for AI bots in WhatsApp groups | My own product. Next.js dashboard and a WhatsApp worker over Redis and BullMQ, Gemini function-calling plugins, Stripe billing. |
| **HireFlow360** | AI resume intake, [live](https://hireflow360.vercel.app) | FastAPI service that parses PDF, Word and scanned resumes with OCR, spaCy, LangChain and Gemini, then asks candidates for missing details on WhatsApp. |

### Public work

- **[Munshi](https://github.com/saibharath954/Munshi)**: an order desk that learns each kirana shop's words for a product ("blue wala 2 cartoon"). On an 8-week synthetic benchmark (10 simulated shops, 417 order lines), auto-accepted lines rose from 31% to 98%, against 23% without memory, with 0 wrong accepts vs 9.
- **[sql_repair_env](https://github.com/saibharath954/sql_repair_env)**: an OpenEnv RL environment where an agent repairs broken SQL, live as a [Hugging Face Space](https://huggingface.co/spaces/bharath1675/sql-repair-env). Qwen2.5-1.5B post-trained in it with SFT, then GRPO (4-bit QLoRA).
- **[Autonomous-QA-Agent](https://github.com/saibharath954/Autonomous-QA-Agent)**: product docs and page HTML in, grounded test cases and Selenium scripts out.
- **[Explainable-AI-for-Anomaly-Detection](https://github.com/saibharath954/Explainable-AI-for-Anomaly-Detection)**: fraud detection with a SHAP explanation for each flag.
- **[Price-Drop-Alert](https://github.com/saibharath954/Price-Drop-Alert)**: a live price tracker with a 30-minute Playwright scraper, price history and email alerts.
- **[Shopify-Insights-Service](https://github.com/saibharath954/Shopify-Insights-Service)**: multi-tenant Shopify ingestion with signature-checked webhooks and a BullMQ queue.

### Stack

**Production:** TypeScript, Node.js (Fastify), Next.js, Expo, Flutter, PostgreSQL, Redis and Bull, DBOS, Gemini and OpenAI, WhatsApp Cloud API, Meta Conversions API, Razorpay.
**ML and Python:** FastAPI, LangChain, PyTorch, Hugging Face (SFT, GRPO, QLoRA), ChromaDB, SHAP.

[LinkedIn](https://www.linkedin.com/in/sai-bharath-pediredla-412a75259/) · saibharath1675@gmail.com
