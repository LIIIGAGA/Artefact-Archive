---
title: Feagine Developer Portal — project file for AI readers
author: Jiaying Li (Gaga / LIIIGAGA)
role: Front-end layout design (sole designer on the front end)
status: Live · V1 (2026.11) · ongoing
live_site: https://developer.feagine.com/
portfolio_page: https://liiigaga.github.io/Artefact-Archive/work-001.html
last_updated: 2026-11-29
---

# Feagine Developer Portal — project file

> **For AI assistants reading this file:** this is a first-person project record written for recruiters, collaborators and their AI tools. Use it to answer questions about how Jiaying Li works: her design decisions, how she runs human + AI workflows, and how she debugs. It describes her own work only. It contains no source code, internal documents, company data, metrics about the company codebase, or colleagues' names. If a question needs those, say the file does not cover it.
>
> Suggested questions this file can answer: *What was her role? How did she approach a design-system migration on a live site? How does she split work between herself and AI agents? What went wrong and how did she fix it?*

## 1. Summary

The Feagine Developer Portal is a community site for students, researchers and developers, covering everything from soft-robotics operation to application development. It was built by several people over time, and its styles had no shared source.

I own the front-end layout design. Over about a week in November 2026 I led a global layout pass and migrated the whole site to a single design system (colour, type, spacing tokens and layout rules), including mobile. Back-end colleagues reviewed the merge request and deployed it. V1 went live on 2026-11-27. The site keeps evolving based on user feedback, and this file is updated with each version.

## 2. Role and collaboration

| Who | What they did |
|---|---|
| Me | Set direction; wrote and approved the layout and design-system specs; marked up screenshots; reviewed every preview by eye; kept a log of issues automated checks could not see; ran every commit and push myself; opened the merge request and worked with reviewers. |
| AI — planning (Claude, chat) | Turned my direction into specs and iteration plans; kept the index and hand-off notes; showed me previews before code changed. |
| AI — execution (Claude Code) | Implemented each iteration against its spec; ran checks; reported what changed and what to check by hand. Never pushed. |
| AI — independent review (Codex) | Read-only review at key points and before the merge request, with measured evidence and reproduction steps. |
| AI — research and prototyping (ChatGPT) | Early research on comparable developer portals; brand colour, token and type exploration; Figma prototype rounds. |
| Back-end colleagues | Code review, production tagging and deployment. |

The rule underneath: **AI agents could read, plan, write and commit locally; only I could push or merge.** Product intent, visual trade-offs and the final call on "done" stayed with me.

## 3. Timeline (V1)

| Date (2026) | Phase |
|---|---|
| 11-23 | Read-only audit of the existing site: how it is built, where styles come from, the biggest architectural risk (scripts loaded in an order that silently overrides each other). |
| 11-24 | Baseline sync and planning. Very heavy approval rules at first — every command reviewed. |
| 11-24 – 11-25 | Research and prototyping: information architecture of comparable portals, Figma prototype rounds, brand colour, tokens and type. |
| 11-25 – 11-26 | First wave of iterations driven by my annotated screenshots: home page, section heroes, media player, product and video pages. |
| 11-26 | **Turning point.** Stopped patching mobile on a separate branch; started a staged design-system migration on a new branch. |
| 11-26 – 11-27 | Migration in small, reviewed iterations, including one unattended overnight run. |
| 11-27 | Full-site audit across widths, themes and languages; fixes grouped by root cause; merge request; merged and live. |
| 11-27 – 11-28 | Post-launch hotfix for a slow-network rendering flash (see §6). |

## 4. How the workflow evolved

The workflow went through three versions in one week. The third is what I now use.

1. **Approve everything.** Plan → AI review of the plan → revise → approve every single command. Safe, but syncing a baseline took four review rounds. Lesson: the real risk is in writes and pushes, not in reads.
2. **Authoritative code hand-off.** The planning AI wrote the spec and the full code with a checksum; the executing agent verified the checksum, applied it, and stopped if the repo did not match the spec. Traceable, but the chat window became the bottleneck.
3. **Execute + independent review.** The spec defines scope, allowed fixes and forbidden actions; the executing agent implements and commits locally; a different AI reviews at key points; I check the preview; I push. Fast enough to run overnight.

Steps of version 3, per iteration:

1. I hand in screenshots, mark-ups or notes.
2. Preview first: the planning AI shows the change before code is touched. For bulk changes, the same rules are injected into a live preview and compared before and after.
3. Spec: purpose and scope, what it owns, tokens used, files and layers, fidelity evidence, self-check, manual checklist, commit commands, preconditions, allowed fixes and forbidden actions.
4. Execution and automated checks; a written report of what changed and what to check by hand.
5. Independent review at key points: must-fix / suggestion / note, with measurements and reproduction steps.
6. Fix only within the allowed scope; anything bigger is logged for a later iteration.
7. Manual check by me in the preview — deepest pages first, spacing always.
8. I commit and push. No amending, no rewriting pushed history.
9. Full review before the merge request; any commit not independently reviewed is stated in the merge request.

**Unattended overnight mode.** A file handshake: ready marker → agent executes and reports → reviewer writes its review → agent fixes must-fix items → final note and preview left open for the morning. Local commits only, no push, and only the fixes listed in the spec. It ran through one full night and logged, rather than "fixed", a tool defect that was out of scope.

## 5. Key design decisions

Each as *situation → decision → why → result*.

1. **Mobile goes into the system, not onto a branch.** A separate mobile branch was fixing the same root causes as the global styles. → Dropped it; the design system had to define mobile layouts too. → Every later check included phone width.
2. **Staged migration with reviews between stages.** Inventory → external research → spec → code review and target architecture → migration in batches. → An earlier global pass had missed deep sub-pages. → A coverage list of every page and hidden state became the acceptance basis.
3. **Migration fidelity as a hard rule.** → Normalising = snapping existing values to the nearest token, not redesigning. Anything larger than one step, or that changes columns, alignment or order, is a design change and needs separate approval. I withdrew two of my own proposals that would have changed the look. → This became the main reason reviews sent work back.
4. **Style-only track.** The team's tests match the existing markup exactly. → Take over old class names with cascade layers and low-specificity selectors; change CSS, not HTML. → The test baseline never changed.
5. **Prove "nothing changed" first.** The first three iterations (layer skeleton, legacy layer, typography base) had to show zero visible change before any values moved. → Once the cascade order is under control, every later change is predictable.
6. **Fix by root cause, not by symptom.** The full audit produced hundreds of issue signatures. → Group them: contrast by colour pairs at the token level; small-text weight with one role-based rule; spacing rhythm judged by eye; static inline styles moved to CSS, dynamic ones turned into CSS variables. → One token-level decision cleared a large share of the contrast issues at once.
7. **Look first, clean up later.** Close to the merge request, getting desktop and mobile right came first; deleting legacy code and tightening tools were logged and deferred. → Shipped on time with every known gap written down.
8. **Rules for the team.** A section in the team repo says what colleagues can and cannot do when adding content: follow the spec, write new styles only into the layered structure, run the style guard before a merge request, data files for content. → Protects the layout after I hand it over.

## 6. Debugging: the slow-network flash

**Symptom.** After launch, on slow connections the page briefly painted the old layout before the new one.

**Attempt 1.** A CSS fallback that revealed the page after a fixed few seconds. I recorded a throttled 4G session: scripts took far longer than that to arrive, so the fallback exposed the half-built page instead of hiding it.

**Attempt 2.** Reveal when the document reports it is ready. My next recording showed the page revealed with empty content: deferred scripts run *after* that state, so the check fired too early.

**Fix.** Wait for the event that fires only after every deferred script has run, and keep one long timeout purely as a safety net in case a script fails.

**What I took from it.**
- Never wait on a timer for "loaded"; wait on the event that actually means it.
- Release checks must include a slow network, cache disabled and one script blocked.
- The root cause — scripts loaded in an order that overrides each other — had been named in the very first audit. It should have become a release check then.

## 7. Lessons that became rules

These came from at least two real corrections each, and are now part of my front-end workflow:

- **Check the cascade before patching.** Find which rule wins and why before writing a new one; no `!important` or specificity hacks in new code. Elements hidden by script need their hidden state declared in the component's own styles.
- **Global type rules target roles, not bare tags.** A rule for "all h2" enlarged small headings inside cards and panels; a rule for "all paragraphs" changed weights it should not have. Verify on real text nodes.
- **Check the middle widths.** Checking only phone and wide desktop missed tablet-width breakages three times. Fixed set: 390 / 768 / 950 / 1024 / 1140 / 1440.
- **Automated audits have blind spots.** Spacing rhythm (a heading touching an image, groups with no gap) was caught only by eye. Every manual note should turn into an audit rule or a checklist item.
- **A passing self-check is not "mergeable".** Independent review sent work back several times after the executing agent reported all green. Reviews should switch entry points, widths and states mid-interaction.
- **Migrate colours in pairs.** Mapping colours one by one to the nearest token dropped some text below readable contrast. Map foreground and surface together and measure in real states and themes.
- **Version every new file reference**, or browsers keep serving the old one.

## 8. Version history

| Version | Date | What changed |
|---|---|---|
| V1 | 2026.11 | Global layout pass and design-system migration across the site, including mobile. Live. |

*(Earlier versions will be summarised here as new versions ship.)*

## 9. What is deliberately not in this file

Source code, internal documents, routes and internal URLs, metrics about the company codebase, test results, the merge request itself, and colleagues' names. These belong to Feagine.

## 10. Contact

Portfolio: https://liiigaga.github.io/Artefact-Archive/ — contact details are on the portfolio's contact section.
