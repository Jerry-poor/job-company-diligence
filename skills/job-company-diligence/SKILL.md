---
name: job-company-diligence
description: 从求职者视角调查公司的经营状况、岗位真实性、员工口碑与风险。用户要求公司背景调查、求职尽调、避雷、值不值得去、岗位分析或就业风险判断时使用。
---

# Job Company Diligence

## Overview

Use this skill when the user wants an objective company diligence report for job-search decisions. The default output is a Chinese deep-dive Markdown report with citations, saved to `F:\Git\job-company-diligence\reports`, plus a short chat summary.

Load these references before writing:

- `references/report-template.md` for the required report structure
- `references/source-policy.md` for evidence, citation, and confidence rules
- `references/source-checklist.md` for search coverage and query patterns

## Inputs

- Required: company name
- Strongly recommended: target role
- If the role is missing, ask once. If it is still unavailable, continue with `general` as the role slug and write the report from a generic candidate perspective.
- If the company name is ambiguous, resolve it using the official site, HQ location, or product context and state the assumption near the top of the report.

## Workflow

### 1. Set the scope and output path

- Confirm the company and target role.
- Use the report filename format `YYYY-MM-DD-company-slug-role-slug.md`.
- Save every report to `F:\Git\job-company-diligence\reports`.
- Use lowercase ASCII slugs when practical. Replace spaces and punctuation with hyphens. If a stable ASCII slug is unclear, use a short safe slug and keep the full Chinese company or role name inside the report title.

### 2. Gather high-trust company facts first

Start with the most reliable sources before looking at community posts:

- Official company site, about page, newsroom, careers page
- Investor relations, annual reports, SEC or HKEX filings, or other regulator disclosures
- Authoritative company databases or major funding databases
- Reputable interviews with founders or leadership teams
- The company's own job postings for team scope, required skills, and hiring signals

Capture at minimum:

- founding year
- headquarters
- employee count or credible range
- industry and product category
- current stage: startup, growth, or mature
- business model, customer type, and major competitors
- funding history, investors, profitability signals, layoffs, restructurings, or business contraction
- founders and current leadership

### 3. Expand to market, hiring, and risk checks

For the target role, collect:

- core responsibilities
- apparent team type and likely reporting line
- required skills or tech stack
- whether the role looks like backfill, replacement, expansion, or evergreen pipeline hiring

For risk checks, look for:

- layoffs or hiring freezes
- labor disputes or wage issues
- lawsuits, regulatory action, or major negative news
- product shutdowns, shrinking business lines, or strategic retreat

### 4. Collect community signal carefully

Prioritize the platforms named by the user when available:

- Xiaohongshu
- Hacker News
- V2EX
- Maimai
- Zhihu

Expand only when helpful:

- Glassdoor
- Reddit
- Blind
- Boss Zhipin discussion areas

Summarize recurring patterns instead of isolated anecdotes. Focus on:

- overtime intensity
- management style
- engineering culture or technical quality
- compensation complaints
- reasons people leave
- team stability and promotion signals

### 5. Write the report

- Follow `references/report-template.md` exactly. Do not omit any of the seven requested sections or the final summary.
- If reliable public information is missing, write `未找到可靠公开信息` instead of guessing.
- Every section must contain source-backed claims or an explicit absence statement.
- Distinguish verified facts from community claims. Community claims must remain paraphrased and labeled with confidence.
- Include a final `来源清单` section with grouped links.

### 6. Return the chat summary

After saving the report, reply in chat with five concise points:

- company operating condition
- company stage
- main advantages for candidates
- main risks to watch
- whether it is a reasonable employment option

## Writing Rules

- Write in Chinese unless the user explicitly asks for another language.
- Prefer direct, neutral analysis over persuasive language.
- Do not use long quotations from community posts.
- Flag uncertainty instead of smoothing it over.
- Treat community content as weaker evidence than official filings, official pages, and credible reporting.
