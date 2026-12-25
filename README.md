# Hi, I'm Hari Patel 👋
**CS & AI/ML @ Drexel University (Pennoni Honors) · Full-Stack & ML · Philadelphia, PA**

🔵 &nbsp;Incoming **SAP STAR Intern (Technical Focus)** — starting March 2027

---

## About

Sophomore CS major and AI/ML minor at Drexel University (Class of 2030), building full-stack systems and ML tooling that hold up under real use. I like understanding systems from the ground up — not just making them work, but knowing *why* they work.

Starting in March 2027, I'll be joining **SAP's STAR program** (Technical Focus) in Newtown Square, PA, rotating across teams through all three Drexel co-ops. Outside of class, I co-founded [**Novus**](https://www.linkedin.com/company/novusfinanceprep/), contribute to Hugging Face's **`smolagents`**, and do undergraduate computer vision research at Drexel.

---

## Experience & Open Source

- **Incoming STAR Intern (Technical Focus) @ SAP** *(Mar 2027 – 2030)* — Multi-year rotational internship at SAP's North American HQ spanning all three Drexel co-ops.
- **Open Source Contributor @ [Hugging Face (`smolagents`)](https://github.com/huggingface/smolagents)** *(Dec 2026 – Present)* — Shipped bug fixes and parameterized `pytest` regression tests for step-memory state persistence in `ToolCallingAgent` ([#3404](https://github.com/huggingface/smolagents/issues/3404)), per-run token usage scoping in `MultiStepAgent` ([#3332](https://github.com/huggingface/smolagents/issues/3332)), and a thread-local pauseable timeout controller in `LocalPythonExecutor` ([#3339](https://github.com/huggingface/smolagents/issues/3339)).
- **Undergraduate Researcher @ Drexel University** *(Oct 2026 – Present, Advisor: Dr. Arvin Ebrahimkhanlou)* — Connected a crack-segmentation baseline to a vision-language damage-analysis workflow across 4 repositories, outputting calibrated mm/mm² surface metrics with evidence-validation modules, 3 prompt modes, and 126 passing unit tests.
- **Co-Founder @ [Novus](https://www.linkedin.com/company/novusfinanceprep/)** *(Apr 2026 – Present)* — Career-prep platform helping students break into high finance with a personalized recruiting plan and 10 onboarded industry advisors. Built a multi-tenant Supabase backend (40-table PostgreSQL schema with Row-Level Security) and a Llama 3.3 70B grading pipeline scoring 80+ advisor-reviewed questions (matched manual rubric grades within 2 points on 37/40 test questions).

---

## Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frameworks & ML**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Data, Cloud & Testing**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**AI / LLMs**

![Claude API](https://img.shields.io/badge/Claude_API-CC785C?style=flat-square&logo=anthropic&logoColor=white)
![Groq API](https://img.shields.io/badge/Groq_API-F55036?style=flat-square)
![Llama 3.3 70B](https://img.shields.io/badge/Llama_3.3_70B-0467DF?style=flat-square&logo=meta&logoColor=white)

---

## Featured Projects

### 📈 [MarketPulse](https://github.com/haripatel788/MarketPulse) · [Live](https://marketpulse-ba4x.onrender.com/)
Calibrated stock volatility forecasting API built with FastAPI and a per-stock HAR(1, 5, 22) model fit on 10 years of market data, returning 80% and 95% prediction intervals. Backtested **112,700 predictions across 490 S&P 500 stocks** — outperforming an EWMA baseline on 86% of 474 held-out stocks with 81% empirical coverage on 80% intervals, backed by 27 `pytest` integration tests.
`Python` `FastAPI` `Pandas` `scikit-learn` `Supabase` `pytest`

---

### 🗺️ [Sixth & Market](https://github.com/haripatel788/codefest2026) · [Live](https://sixthandmarket.vercel.app/)
Built in 11 hours at **Philly Codefest 2026** (**9th of 52 teams**). Uses an LLM via an Express proxy (keeping the API key server-side) to classify Philadelphia 311 complaints, paired with a Leaflet map layering FCC broadband data, Census tracts, and complaints to pinpoint digital-access gaps.
`React` `TypeScript` `Express` `Groq API` `Leaflet`

---

### 📝 [PrepGo](https://github.com/haripatel788/PrepGo) · [Live](https://prep-go.vercel.app/)
Full-stack SAT prep platform built with two teammates — **30 active users** completing **300+ practice questions**. Resolved load-induced server crashes from database connection pool exhaustion by implementing a per-session rate limiter.
`Next.js` `TypeScript` `Tailwind CSS` `Vercel`

---

## Find Me

[![Portfolio](https://img.shields.io/badge/Portfolio-haripatel788.github.io-black?style=flat-square&logo=github)](https://haripatel788.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/haripatel788/)
[![Email](https://img.shields.io/badge/Email-Say_hi-EA4335?style=flat-square&logo=gmail)](mailto:haririteshpatel@gmail.com)
