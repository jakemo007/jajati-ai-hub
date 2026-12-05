# Handover: Jajati AI hub, first version (7 Nov 2026)

Status: **on GitHub** (`jakemo007/jajati-ai-hub`, public). Hosting: Cloudflare Pages at `https://jajati-ai-hub.pages.dev`
(see `docs/deployment.md`). A Worker created first by mistake is to be deleted once Pages is live.

| Deliverable | Where |
| --- | --- |
| Source code | `C:\Github\jajati-ai-hub`, https://github.com/jakemo007/jajati-ai-hub |
| Run it locally | `npm install`, then `npm run dev` or `npm run build && npm run preview` → http://localhost:4321 |
| How it works, how to add content | `README.md`, `docs/templates/` |
| Test report | `docs/test-report.md` |
| Analytics | `docs/analytics.md` |
| SEO checklist | `docs/seo-checklist.md` |
| Deployment, steps 1 to 10 | `docs/deployment.md` |
| Instagram bio, link title, CTAs, pinned comments, UTM links | `docs/instagram-links.md` |

## Resource inventory

Copied from `Documents\AI\scripts\cheatsheets-public\` only. The 7 files are byte-identical to the source
(SHA-256 compared), served unchanged at `/resources/<file>`.

| File | Size | Sheet | Page |
| --- | --- | --- | --- |
| `prompt-5-prompts.pdf` (2 pages) | 417 KB | PROMPT | `/free-resources/chatgpt-prompt-cheatsheet/` |
| `prompt-5-prompts-1.png` | 181 KB | PROMPT, page 1 | same |
| `prompt-5-prompts-2.png` | 154 KB | PROMPT, page 2 | same |
| `sach-ai-jhooth-cheatsheet.pdf` (1 page) | 226 KB | SACH | `/free-resources/ai-hallucination-cheatsheet/` |
| `sach-ai-jhooth-cheatsheet.png` | 170 KB | SACH | same |
| `rag-notebooklm-cheatsheet.pdf` (1 page) | 233 KB | RAG | `/free-resources/rag-notebooklm-cheatsheet/` |
| `rag-notebooklm-cheatsheet.png` | 181 KB | RAG | same |

**Not copied (private):** `scripts\cheatsheets\` (including `dm-links.json`), `tools\ig_keyword_dm.py`, `.env.local`,
the audit that names the commenters, video files. `.gitignore` also blocks `cheatsheets/`, `dm-*.json`, `*ledger*.json`
and `.env*`, and `npm run check:dist` fails if a DM, ledger or `.env` file, an email address, or a handle other than
@jakemo007 / @jajatiai ends up in the built site.

**Made for the site:** 4 social preview images (`public/og/`), favicons, and the typed text of each sheet on its page.

## Published prompts (23)

| Prompt page `/prompts/<slug>/` | Category | Source |
| --- | --- | --- |
| `role-context-task-format` ★ | Prompt engineering | PROMPT sheet, template |
| `chatgpt-resume-prompt` ★ | Resume and career | PROMPT sheet, prompt 1 |
| `leave-email-prompt` ★ | Productivity | PROMPT sheet, prompt 2 |
| `class-12-topic-explainer-prompt` ★ | Education | PROMPT sheet, prompt 3 |
| `interview-practice-prompt` ★ | Interview prep | PROMPT sheet, prompt 4 |
| `festival-offer-captions-prompt` ★ | Business and marketing | PROMPT sheet, prompt 5 |
| `show-an-example-prompt` | Prompt engineering | PROMPT sheet, bonus trick 1 |
| `step-by-step-prompt` | Prompt engineering | PROMPT sheet, bonus trick 2 |
| `ask-me-3-questions-first` ★ | Prompt engineering | YouTube Short "AI Ko Guess Mat Karne Do" |
| `explain-in-3-steps` | Education | "3 tricks" reel and Short, trick 1 |
| `quiz-me-prompt` | Education | "3 tricks" reel and Short, trick 2 |
| `video-script-structure-prompt` | Content creation | "3 tricks" reel and Short, trick 3 |
| `say-i-dont-know-prompt` ★ | Fact-checking | SACH sheet, copy-paste line |
| `source-for-every-fact-prompt` | Fact-checking | SACH sheet, copy-paste line |
| `answer-only-from-document-prompt` | Fact-checking | SACH sheet, copy-paste line |
| `debug-error-message-prompt` | Coding | Written for this site (Dec 2026) |
| `explain-code-line-by-line-prompt` | Coding | Written for this site (Dec 2026) |
| `write-unit-tests-prompt` | Coding | Written for this site (Dec 2026) |
| `sql-query-help-prompt` | Coding | Written for this site (Dec 2026) |
| `code-review-prompt` | Coding | Written for this site (Dec 2026) |
| `project-report-outline-prompt` | Education | Written for this site (Dec 2026) |
| `cover-letter-prompt` | Resume and career | Written for this site (Dec 2026) |
| `study-plan-prompt` | Education | Written for this site (Dec 2026) |

★ = featured (shown under Popular). The first 15 prompt texts are taken from the sheets or scripts; the 8 added on 4 Dec 2026 (coding, project report, cover letter, study plan) are written for this site. No example outputs are shown,
because none were saved; each prompt page says so instead of inventing one.

## Published episodes (11)

| # | Page `/episodes/<slug>/` | Date | YouTube | Instagram | Sheet |
| --- | --- | --- | --- | --- | --- |
| 1 | `tokens` | 30 Oct 2026 | rBdvln_vaME | (none known) | none |
| 2 | `context-window` | 2 Nov 2026 | Pko5jMeTMHE | DfPy2BvtGLI | none |
| 3 | `hallucination` | 3 Nov 2026 | YdcDpEGoYP0 | DfT0SVONTW6 | SACH |
| 4 | `rag` | 5 Nov 2026 | 0EZYoUYOtM8 | DfYw8uHChUf | RAG |
| 5 | `prompt-engineering` | 6 Nov 2026 | kHaRG06jrrM | DfaHvKvixjC | PROMPT |
| 6 | `ai-agents` | not set | not added | not added | none (AGENT keyword) |
| 7 | `interview-prep` | not set | not added | not added | PROMPT |
| 8 | `office-email` | not set | not added | not added | PROMPT |
| 9 | `ai-se-padhai` | not set | not added | not added | PROMPT |
| 10 | `business-post` | not set | not added | not added | PROMPT |
| 11 | `temperature` | not set | not added | not added | none (comment question, no keyword) |
| 12 | `system-vs-user-prompts` (title "System Prompt") | not set | not added | not added | SYSTEM (sheet page `system-prompt-cheatsheet`, short link `/system`) |
| 13 | `embeddings` | not set | not added | not added | none (comment question, no keyword) |

Episodes 6 to 13 have pages (text version, notebook, quiz, sources) but no `published:` date or `videos:` links yet.
Add them to the front matter once the Reels and YouTube videos are live; never add a link that is not real.

Each has a text version from the script, sources, a 3-question quiz, related prompts, and "Mark as completed".

**Code notebooks (from 9 Nov 2026).** The long-form videos come with a Python notebook. It lives in `notebooks/` at the
repo root, so it is on GitHub but **not** in the website build (Astro ships only `src/` and `public/`). To link one, add
`notebook: { file, about }` to the episode's front matter. The page then shows an "Open in Google Colab" / "View on
GitHub" card. Also add a row to `notebooks/README.md`. `tests/check-dist.mjs` fails if:

- a referenced notebook is missing
- an `.ipynb` reaches `dist/`
- a notebook contains a local file path or an email address

Episodes 1 to 17 link their notebooks (`ep1-tokens-explained.ipynb` to `ep17-fine-tuning-rag-explained.ipynb`).

**Episode 14, Practical RAG (19 Nov 2026).** The old Coming Soon page `practical-rag-applications.md` is now the published
Episode 14 page (same URL). It has the notebook, 3 sources (OpenAI retrieval guide, OpenAI file search, Anthropic
Contextual Retrieval), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it). It has no `videos:` or
`published:` yet: the video is not made, and links are added only when real ones exist. No comment keyword and no sheet.

**Episode 15, Resume Bullets from a Project (21 Nov 2026).** The old Coming Soon page `resume-bullets-from-projects.md` is
now the published Episode 15 page (same URL). It has the notebook (a bullet checker: verb, number and method out of 3, and
any number that is not in the facts; a 20-question test with 18 right), 2 sources (Laszlo Bock's X-Y-Z formula via Auburn
University, Anthropic's Reduce hallucinations), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it).
It has no `videos:` or `published:` yet: links are added only when the real uploads exist. No comment keyword and no sheet.

**Episode 16, LLM Fundamentals (21 Nov 2026).** The old Coming Soon page `llm-fundamentals.md` is now the published
Episode 16 page (same URL). It has the notebook (a toy next-word model: 9 made-up sentences, "your" -> time 50%, help
33%, reply 17%; it writes "the capital of australia is sydney" at 67/33, and gets canberra once two more sentences are
added), 5 sources (three Google Machine Learning Crash Course pages, the Claude Help Center on knowledge cutoffs, the
InstructGPT paper), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it). No `videos:` or
`published:` yet, no comment keyword and no sheet. The body uses `>` quotes, not code fences (fences break 360 px).

**Episode 17, Fine-tuning ya RAG (22 Nov 2026).** The old Coming Soon page `fine-tuning-vs-rag.md` is now the published
Episode 17 page (same URL). It has the notebook (two toys and 3 made-up notices: the date changes from 10 to 15 december,
RAG answers 15 with `[source: notice-1]`, the fine-tune toy says 10 until it is retrained; a checker sorts 6 made-up cases
into RAG 2, FINE-TUNE 2, RAG + FINE-TUNE 1, PROMPT 1), 4 sources (OpenAI's accuracy guide, Google's fine-tuning page,
Ovadia et al. 2024, Lewis et al. 2020), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it). No
`videos:` or `published:` yet, no comment keyword and no sheet. `>` quotes and one table, no code fences.

**Episode 18, Evals (22 Nov 2026).** The old Coming Soon page `evals.md` is now the published Episode 18 page (same
URL). It has the notebook (a made-up college help-desk with 10 facts and two toy prompts: on the library question the
friendly v2 looks better, on 10 tests v1 scores 9/10 and v2 6/10; exact match gives v2 0/10; v3 scores 9/10, then 10/10
once the mess fact is added; a user complaint becomes test 11, 10/11), 4 sources (OpenAI's evaluation best practices,
Anthropic's develop-tests page, Anthropic Engineering's demystifying evals, Zheng et al. 2023), a 3-question quiz and 3
related prompts (their `relatedEpisodes` include it). No `videos:` or `published:` yet, no comment keyword and no sheet.
`>` quotes, no code fences.

**Episode 19, Function calling (22 Nov 2026).** The old Coming Soon page `function-calling.md` is now the published
Episode 19 page (same URL). It has the notebook (a toy model and two made-up tools, `get_weather` and `book_slot`:
without tools the toy says it has no live data; with the menu it writes a call for Pune and the log stays empty; the
code runs it, gets 31 °C and sends it back; a vague description makes the toy pick no tool; `book_slot` refuses "kal"
because the day must be monday to friday), 3 sources (OpenAI's function calling guide, Anthropic's how tool use works,
Google's Gemini function calling), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it). No
`videos:` or `published:` yet, no comment keyword and no sheet. `>` quotes, no code fences. The next topic, MCP, has a
new Coming Soon page `mcp.md`.

**Episode 20, MCP (22 Nov 2026).** The old Coming Soon page `mcp.md` is now the published Episode 20 page (same URL).
It has the notebook (3 made-up apps and 4 made-up tools: 12 connectors without a standard, 7 with MCP, 16 and 8 with a
fourth app; a toy weather server answering JSON-RPC style `tools/list` and `tools/call`; one client function the chat
app and the code editor share; a calendar server that plugs in without changing the app; an approval gate before
`book_slot`), 4 sources (the MCP specification and its tools page, Anthropic's launch post, OpenAI's MCP and Connectors
guide), a 3-question quiz and 3 related prompts (their `relatedEpisodes` include it). No `videos:` or `published:`
yet, no comment keyword and no sheet. `>` quotes, no code fences. The next topic, Prompt injection, has a new Coming
Soon page `prompt-injection.md`.

**SYSTEM sheet (12 Nov 2026).** A fourth free resource, `system-prompt-cheatsheet` (5 system prompts for students and
engineers), with files in `public/resources/system-5-prompts*`, previews in `src/assets/resources/`, the short link
`/system` (in `astro.config.mjs` and `public/_redirects`) and the image `public/og/system-prompt-cheatsheet.png`
(`npm run og`). The Instagram keyword SYSTEM points at it, so the page must be live before a "Comment SYSTEM" caption
is posted.

**Audience (12 Nov 2026).** The series is for college students, fresh graduates, working professionals, engineers and
AI engineers. Episode 12 was the first one written under that rule (a student building a chatbot project). Episodes 9
(`ai-se-padhai`) and 10 (`business-post`) were written for other people (a school child, a shop owner). Whether to post
or remake their videos is the owner's decision; it was still open on 12 Nov.

## Coming Soon topics (listed on `/episodes/`, no pages)

1. Prompt injection (`prompt-injection.md`; promised at the end of Episode 20, shown as "Next up": `order: 1`)

The home page and `/start/` show the Coming Soon topic with the lowest `order` as "Next up", so moving that field is
all it takes to change it.

## What you need to do

1. **Review the site** locally: `npm run preview`, open http://localhost:4321 (and the screenshots in `tests/output/`).
2. ~~Create the GitHub repository and Cloudflare project~~ (done 7 Nov; see `docs/deployment.md`).
3. Set the `SITE_URL` **build** variable in Cloudflare to the real address (`docs/deployment.md` steps 3 and 4).
4. **Test on your phone inside the Instagram app**: open the PROMPT sheet link from a DM, try Download and Copy.
5. Turn on Cloudflare Web Analytics (`docs/deployment.md` step 6). Optional: GA4 for campaigns and downloads (`docs/analytics.md`).
6. Update the Instagram bio and link, the YouTube channel link (`docs/instagram-links.md`).
7. **Reply to the 4 people waiting for the PROMPT sheet** with the reply text in `docs/instagram-links.md`
   (after step 6, so the bio link works).
8. Pin the new comments on the Episode 3, 4 and 5 Reels.
9. Google Search Console and sitemap (`docs/deployment.md` step 10).
10. Optional: add a contact email in `src/data/site.ts` (it is empty on purpose).

## Known gaps and choices

- Not tested on a real phone or inside Instagram's in-app browser (only Chrome with phone-size emulation).
- The Cloudflare `_redirects` 302s for `/prompt`, `/sach`, `/rag` can only be tested after deployment
  (`docs/deployment.md` step 7). Locally the fallback pages were tested.
- GA4 and Cloudflare Web Analytics were not tested with real IDs; the no-ID behaviour was.
- No Lighthouse or screen-reader run. Keyboard use, focus rings, skip link and the menu were tested automatically.
- Episode 1 has no Instagram link because none was found; add it to `src/content/episodes/tokens.md` if it exists.
- The spec's "ChatGPT", "Gemini" and "Nano Banana" categories are **tool** filters on `/prompts/`, because a prompt's
  topic (resume, education...) and its tool are different things. Categories and tools with no prompts are hidden.
- The homepage has no "Practical AI tutorials" section and the blog is empty, because there is no such content yet.
- Local Node is 22.0, which limits Astro to version 5 and needs a pinned type checker (see README, Troubleshooting).
