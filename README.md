<h1 align="center">Deepshika K</h1>

<p align="center">
  <b>AI Security &amp; AI/ML Developer</b><br/>
  I build AI systems that check their own work: anomaly detectors tested honestly, and LLM apps that don't trust the LLM.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/deepshikakamal/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:deepshika283@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://github.com/deepshikakamal-08/deepshika-portfolio"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"/></a>
</p>

- **Open to:** AI security and AI/ML roles
- **Studying:** B.Tech CSE at SRM IST, Kattankulathur (2024 – 2028), CGPA 9.04 / 10
- **Hackathons:** 1st place at Aarvam, rank 6 of 166 at haX.baby 404, two Top 50 finals at We Code Coders

## AI security projects

### [RegGuard](https://github.com/deepshikakamal-08/regguard) · [Live demo](https://regguard-sigma.vercel.app/)
Finds anomalies in system logs, explains each flagged session and drafts a CERT-In incident report.
- Evaluated on the full HDFS log (11.2M lines): LSTM trained on normal logs only, F1 **0.931**; Random Forest, F1 **0.997**
- Showed how random splits mislead: on BlueGene/L logs, supervised F1 dropped from **0.99 to 0.24** when tested on future data

`Python` `PyTorch` `scikit-learn` `FastAPI` `React`

### SynLock AI · Industry-mentored team research
A room and equipment booking system where a local LLM reads the request, but only a constraint solver, a validator and atomic SQL commits can approve it.
- No encoded constraint broken across **1,773 requests**
- Found an LLM safety gap: invented groups that passed every database check
- Co-authored an IEEE-format paper

`Qwen3` `OR-Tools CP-SAT` `FastAPI` `MySQL`

### [BriefReady](https://github.com/deepshikakamal-08/briefready) · [Live demo](https://briefready-rose.vercel.app/)
Turns a vague client request into a brief marked Confirmed, Unclear or Missing, with the client's own words as proof.
- Rejects AI quotes that aren't in the source, flags prompt injection and masks contact details
- Falls back to a second AI provider, then to rules, so a review still appears if the AI is down

`Python` `FastAPI` `Sarvam AI`

### [Brandproof](https://github.com/deepshikakamal-08/brandproof) · [Live demo](https://brandproof-opal.vercel.app/)
Checks content against a company's brand rules and approved facts in English, Tamil, Hindi, Tanglish and Hinglish.
- Keeps an AI finding only if it cites a real rule and quotes text that is really in the draft
- Role-based review workflow with an audit log

`Python` `FastAPI` `Hybrid retrieval (BM25 + embeddings)`

## Applied ML projects

### [Fireline](https://github.com/deepshikakamal-08/fireline) · [Live demo](https://fireline-08.streamlit.app)
Wildfire simulator and planner for six firefighting crews in the Nilgiris, built for Ooty Hacks 2026.
- Best plan cut mean burned area by **61%** against sending crews to the nearest fire, over 40 simulated test fires
- Particle filter locates hidden fire from late, noisy sensors (AUC **0.946**)

`Python` `XGBoost` `Streamlit`

### [Namma Ooru](https://github.com/deepshikakamal-08/namma-ooru) · [Live demo](https://namma-ooru-xylp.vercel.app/)
Tamil/English voice app that catches document mismatches before residents apply for local government services. **1st place, Aarvam 24-Hour Hackathon.**
- Name-matching model: **95%** accuracy against 75% for fuzzy matching, on 100 hand-labelled pairs
- Role-based access checked in the page, the API and the database

`FastAPI` `React` `Supabase`

**More:** [Shell & Co. 404](https://github.com/deepshikakamal-08/shell-and-co-404) · [SafeBank Guardian](https://github.com/deepshikakamal-08/safebank-guardian) · [PreeclampSense](https://github.com/deepshikakamal-08/preeclampsense-dashboard) · [Smart Shopping Mall Navigator](https://github.com/deepshikakamal-08/smart-shopping-mall-navigator)

## Hackathon results

| Result | Event | Project | Role |
|---|---|---|---|
| **1st place** | Aarvam 24-Hour Hackathon, Oct 2026 | Namma Ooru | Team lead |
| **Rank 6 of 166** | haX.baby 404 Hackathon, Nov 2026 | [Shell & Co.](https://shell-and-co-404.vercel.app/) | Team captain |
| **Top 50 finalist** | We Code Coders, Nov 2026 | Brandproof | Solo |
| **Top 50 finalist** | We Code Coders, Dec 2026 | BriefReady | Team lead |

## Tech stack

| | |
|---|---|
| **AI security** | Log anomaly detection, prompt-injection defence, PII redaction, access control |
| **ML** | PyTorch, scikit-learn, TensorFlow, XGBoost, pandas, NumPy |
| **Languages** | Python, JavaScript, TypeScript, C++, Java |
| **Backend and web** | FastAPI, Node.js, Express, React |
| **Data** | PostgreSQL, MySQL, SQLite, Supabase, Firebase |
| **Tools** | Docker, Git, Vercel, Netlify, Figma |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/deepshikakamal-08/deepshikakamal-08/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/deepshikakamal-08/deepshikakamal-08/output/github-snake.svg" />
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/deepshikakamal-08/deepshikakamal-08/output/github-snake.svg" />
  </picture>
</p>
