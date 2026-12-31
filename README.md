# Sai Bharath Pediredla

**I build AI agents that businesses pay for, and the checks that catch them when they are wrong.** I architected a multi-tenant WhatsApp agent platform that reached 20+ paying businesses and 10,000+ customer conversations a month, and I onboarded those businesses myself. AI and full-stack engineer in Hyderabad, at Aznt AI. Case studies with the architecture and the numbers: **[sai-bharath.vercel.app](https://sai-bharath.vercel.app)**.

How I deploy:
1. Take the call and onboard the business myself.
2. Ground the agent in its own PDFs, scans and web pages.
3. Turn its repeating conversations into scripted flows that make no model calls, and its live conversations into replay scenarios.
4. Hold replies that invent a price, payment route or web address before they reach a customer.

### Production work (private repos)
- **LamaBots** (Aznt AI, Mar–Aug 2026): our first product, a multi-tenant WhatsApp AI agent platform. I built the first version from scratch and wrote about two-thirds of the surviving code on main; teammates later added the Cloud API transport, broadcasts and Instagram and Messenger. Onboarded 30 to 40 businesses myself after a client's reel brought 150+ inbound calls; 20+ pay. Hard part I can walk you through: keeping every tenant's WhatsApp session alive across redeploys. Also mine: RAG over each business's PDFs, scans and web pages (Gemini embeddings, Redis vector search), fallback across LLM providers, human takeover, the Razorpay billing, and a flow engine I designed from client calls and sold to a food brand as a paid add-on.
- **Reznt** (Aznt AI, Sep 2026 – now): LamaBots' successor. An AI sales agent for WhatsApp, Instagram and Messenger, where one wrong price or payment link costs a real business money. I built its order-capture agent and the **claim judge** that holds replies carrying a price, payment route or link the business never gave, and I am the main author of its **72-scenario replay suite** (43 of its 77 commits). One of three core engineers, with the largest share of its tests.
- **Converznt** (Aznt AI): a warranty-claim desk for auto suppliers that won't answer without a cited source and a passing figure check. Main author: 52% of the code and 82% of the tests (DBOS durable workflows, pgvector retrieval).
- **VDIAL**: a Telugu/English home-services booking app, owner console and API that I built end to end for a client, [on Google Play](https://play.google.com/store/apps/details?id=com.vardhantechnologies.vdial) with 100+ installs (Dec 2026; Expo, Next.js, Fastify). Its booking test fires 60 bookings at once into slots that hold five and ends at exactly capacity with no server error.

Beyond code: I run Reznt's Meta campaigns with lead tracking through the Conversions API and onboard each customer; the two campaigns I ran have brought **4 paid subscriptions** so far.

### Public work
- **[Munshi](https://github.com/saibharath954/Munshi)**: an order desk that learns each kirana shop's words for a product ("blue wala 2 cartoon"). Against a no-memory control, Munshi made 0 wrong orders to the control's 9, and auto-accepted lines rose from 31% to 98% while the control fell to 23%. Offline replay on 10 made-up shops (96 messages, 417 order lines, 8 weeks; memory simulated by a keyword stand-in so anyone can run it).
- **[sql_repair_env](https://github.com/saibharath954/sql_repair_env)**: an OpenEnv RL environment for repairing broken SQL, live as a [Hugging Face Space](https://huggingface.co/spaces/bharath1675/sql-repair-env). I post-trained Qwen2.5-1.5B in it with SFT then GRPO (4-bit QLoRA): mean reward 0.288 → 0.549 on 30 seeded episodes, but 29 of those 30 prompts also appear in training, so this is not a held-out result.

Earlier: [Autonomous-QA-Agent](https://github.com/saibharath954/Autonomous-QA-Agent) (RAG-grounded test generation) and [Explainable-AI-for-Anomaly-Detection](https://github.com/saibharath954/Explainable-AI-for-Anomaly-Detection) (fraud detection with SHAP).

**Stack I ship production work on:** TypeScript, Node.js (Fastify), Next.js, Expo, Flutter, PostgreSQL with pgvector, Redis and Bull, DBOS, Gemini and OpenAI, WhatsApp Cloud API, Meta Conversions API, Razorpay. **In public repos:** Python, Hugging Face (SFT, GRPO, QLoRA), ChromaDB, Selenium, SHAP.

[LinkedIn](https://www.linkedin.com/in/sai-bharath-pediredla-412a75259/) · saibharath1675@gmail.com
