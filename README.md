# Recruiter AI Kit

Free browser tools for recruiters: a Boolean search generator and a rule-based recruiting assistant. No sign-up, no API key, everything runs in your browser.

**Live app:** https://slimjr88.github.io/recruiter-ai-kit-/

## What's inside

- **Boolean Search Generator**: paste a job title or job description and get ready-to-use search strings. Title synonyms and skill groups are built in for common roles. The generator stays within LinkedIn's limits on AND conditions.
- **Recruiting assistant**: a rule-based helper for Boolean strings, skill matching and interview questions. It works offline and sends no data to a server.

## Recruiter AI Kit as an agent skill

There is also an extended version for AI agents such as Claude Code. It covers perm, temp and contract hiring for any role and market:

- live job-market and pay data (via Agensi tools)
- LinkedIn and Google X-Ray sourcing strings, plus GitHub for tech roles
- job ads in perm, temp and contract variants
- fair CV screening and scoring with knock-out criteria
- outreach sequences and structured interview kits
- DACH and international pay ranges, plus compliance notes (AÜG, IR35, AWR, 1099/W-2)

The skill is available on [Agensi](https://www.agensi.io).

## Run locally

```bash
git clone https://github.com/SlimJr88/recruiter-ai-kit-.git
cd recruiter-ai-kit-
# open index.html in your browser
```

The app is plain HTML, CSS and JavaScript (`index.html`, `styles.css`, `app.js`), with no build step. GitHub Pages deploys it through `.github/workflows/static.yml`.

## Feedback

Ideas or bugs? Open an issue.
