## AI adoption and change lead who builds working AI tools

I lead measured, governed AI adoption, and I build the tools that work needs with an LLM as pair-programmer. Everything below runs on synthetic data and was tested before anything was claimed about it.

### Try one in 30 seconds

Each demo opens in your browser on a worked example. Nothing to install, no sign-in, no real data.

<table>
<tr>
<td width="30%"><a href="https://mleswell-ai.github.io/ai-use-case-triage/"><img src="https://raw.githubusercontent.com/mleswell-ai/mleswell-ai/main/assets/triage.png" alt="AI use-case triage showing a proposed AI use rated Red, with the sign-off route and next steps"></a></td>
<td><b>AI use-case triage</b> &nbsp;<sub>GOVERNANCE</sub><br>
Staff get a fast, consistent answer on a proposed use of AI. Published rules, not a model, set the risk tier, the sign-off route and the conditions.<br>
<a href="https://mleswell-ai.github.io/ai-use-case-triage/"><b>Live demo</b></a> | <a href="https://github.com/mleswell-ai/ai-use-case-triage">Code</a> | 93 tests</td>
</tr>
<tr>
<td width="30%"><a href="https://mleswell-ai.github.io/ai-capability-diagnostic/"><img src="https://raw.githubusercontent.com/mleswell-ai/mleswell-ai/main/assets/diagnostic.png" alt="AI capability diagnostic start page: twelve scenarios, five competences, a 0 to 20 rubric and four risk tiers"></a></td>
<td><b>AI capability diagnostic</b> &nbsp;<sub>CAPABILITY</sub><br>
Measures what people do in 12 work scenarios, not course attendance or self-rating, and shows confidence beside capability to catch confident but wrong.<br>
<a href="https://mleswell-ai.github.io/ai-capability-diagnostic/"><b>Live demo</b></a> | <a href="https://github.com/mleswell-ai/ai-capability-diagnostic">Code</a></td>
</tr>
<tr>
<td width="30%"><a href="https://mleswell-ai.github.io/cohort-lens/"><img src="https://raw.githubusercontent.com/mleswell-ai/mleswell-ai/main/assets/cohort-lens.png" alt="Cohort Lens headlines view on fictional sample data, with the finding stated first"></a></td>
<td><b>Cohort Lens</b> &nbsp;<sub>PRODUCT OWNERSHIP</sub><br>
A free, browser-only analytics app for a job usually done by paid subscription tools. The finding leads every page and data never leaves the device.<br>
<a href="https://mleswell-ai.github.io/cohort-lens/"><b>Live demo</b></a> | <a href="https://github.com/mleswell-ai/cohort-lens">Code</a> | 49 tests</td>
</tr>
</table>

**Research synthesis skill** - a skill for Claude that makes an evidence review show its working: the sources, how many independent studies agree, and how sure you can be. [Worked example](https://github.com/mleswell-ai/research-synthesis-skill/tree/main/examples/copilot-time-saving) | [Code](https://github.com/mleswell-ai/research-synthesis-skill) | 55 tests

### In build: AI Adoption Control Tower

A weekly decision pack for an AI steering group, produced by a governed multi-agent system (one orchestrator, investigator agents, an independent reviewer) inside a rules-based workflow. Rules set the risk tiers and do the arithmetic, a named person approves, and every decision is logged.

| Stage | Status |
| --- | --- |
| Version 1: fixed workflow | Built. 233 automated tests pass. |
| Version 2: agent runtime, investigator and reviewer | In build. |
| Evaluation: version 2 against version 1 and against a single agent | Method fixed before any version 2 code was written. Not yet run. The code and results will be published together, whichever way the comparison falls. |

### How I build

- **Product-owned by me**, with an LLM as pair-programmer: I make the design decisions and decide what counts as working.
- **Synthetic data only**: every organisation and person in a demo is fictional.
- **Tests before claims**: a figure appears only if a test or a measured run produced it.
- **Governance by design**: rules decide risk, a named person approves, and decisions are logged.
