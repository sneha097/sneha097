<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Sneha Singh, full-stack and AI developer. LIFE OS and PromptProof are live. Systems Engineer at Infosys. First place in 5+ hackathons." />
</p>

<p align="center">
  <a href="https://lifegrid-os.vercel.app"><b>LIFE OS demo</b></a> &nbsp;·&nbsp;
  <a href="https://promptproof.vercel.app"><b>PromptProof demo</b></a> &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/sneha-singh-b9b52723b/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://www.leetcode.com/sneha__9">LeetCode</a> &nbsp;·&nbsp;
  <a href="mailto:snehasinghaug09@gmail.com">Email</a>
</p>

I design, build and deploy full-stack AI applications in **TypeScript/Next.js** and **Java/Spring Boot**. By day I'm a Systems Engineer at **Infosys** in Pune, India, where I build the test automation that decides whether a release ships.

## Featured work

### [LIFE OS](https://github.com/sneha097/Life-OS): one place for everything you'd otherwise text yourself

Write "Dinner 2400 with Rahul and Priya" and it splits the bill. Save a password and it's encrypted before it leaves your device. Ask "when is my train?" and it answers from your own notes.

<a href="https://lifegrid-os.vercel.app"><img src="https://raw.githubusercontent.com/sneha097/Life-OS/main/docs/screenshots/home.png" width="100%" alt="LIFE OS home screen: a message box on the left and an illustrated cupboard with a shelf, locker, diary, bills and money on the right" /></a>

- **AI output is verified:** tested rules read most English and Hinglish messages. Gemini handles the rest, and any value that isn't in the original message is discarded.
- **Hybrid RAG search:** keyword and pgvector results are merged with reciprocal rank fusion, and answers name the notes they used.
- **Private by design:** in-browser AES-GCM encryption, passkey unlock, and row-level security on every table.
- **Fast:** tab switches take under 0.1 s on a slow phone connection. Lighthouse mobile scores are 94 for performance and 100 for accessibility.

`Next.js` `React` `TypeScript` `Supabase` `PostgreSQL` `pgvector` `Drizzle` `Gemini`

**[Live demo](https://lifegrid-os.vercel.app)** (no sign-up needed) · **[Code](https://github.com/sneha097/Life-OS)**

### [PromptProof](https://github.com/sneha097/PromptProof): release testing for LLM applications

An LLM can give a different answer every time, so a simple pass or fail isn't enough. PromptProof runs regression suites against a RAG chatbot I built, then shows what got better or worse since the last run.

- **A judge that earns trust:** the LLM judge's verdict counts only after it agrees with human labels at least 85% of the time.
- **Honest metrics:** provider outages are recorded as errors, not quality failures, so they don't distort the pass rate.
- **Guarded streaming:** answers stream over SSE while a canary check blocks system-prompt leaks mid-response.
- **Gated deploys:** 160+ automated tests run in GitHub Actions, and a red build never reaches production.

`Java 21` `Spring Boot` `React` `TypeScript` `PostgreSQL` `pgvector` `Docker` `REST Assured`

**[Live demo](https://promptproof.vercel.app)** (first load takes 1–2 min) · **[Code](https://github.com/sneha097/PromptProof)**

## Experience

**Systems Engineer, QA Automation · Infosys** &nbsp; <sub>Aug 2025 – Present</sub>

- Cut release cycle time by **20%** with a REST Assured and TestNG suite covering 35+ endpoints, enforced as a CI/CD quality gate.
- Reduced manual regression effort by **40%** by automating 120+ UI scenarios with Selenium and Cucumber, run in parallel on BrowserStack.
- Caught **50+ defects** before production across Oracle E-Business Suite workflows.

**Backend Development Intern · Lenstrack** &nbsp; <sub>Jul 2025 – Aug 2025</sub>

- Shipped **10+ secure REST APIs** in Node.js, Express and MongoDB, with JWT authentication and role-based access.

## Toolkit

| Area | Technologies |
| :-- | :-- |
| **Frontend** | React, Next.js, TypeScript, Tailwind CSS |
| **Backend** | Java, Spring Boot, Node.js, Express, REST, JWT |
| **Data** | PostgreSQL, pgvector, MongoDB, Oracle SQL |
| **AI** | RAG, embeddings, LLM evaluation, prompt-injection defence |
| **Quality and delivery** | Selenium, REST Assured, TestNG, Cucumber, GitHub Actions, Docker, AWS |

## Recognition

- **1st place in 5+ hackathons** across health tech, sustainability and web development
- **Rank 239 of 10,000+** in GeeksforGeeks Weekly Coding Contest 163
- **AWS Certified Cloud Practitioner** and **Wipro Java Full Stack** certified

<p align="center">
  <b>Want to talk about a role or a project?</b> <a href="mailto:snehasinghaug09@gmail.com">snehasinghaug09@gmail.com</a>
</p>
