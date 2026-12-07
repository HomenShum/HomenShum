<a href="https://homenshum.github.io/">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/brand/compact-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/brand/compact-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.svg">
    <img alt="Homen Shum: An agent's claim that it finished is worthless unless the proof could have failed." src="assets/brand/banner-light.svg" width="100%">
  </picture>
</a>

<p align="center">
I build the evidence layer that makes agent work checkable.<br>
<a href="https://github.com/HomenShum/proof-driven-development"><b>Proof-Driven Development</b></a> &mdash; the method, in one page. No framework. No install.
</p>

---

### Build or adopt a project

[Explore my skill graph](https://homenshum.github.io/skills/) to see how capabilities connect to public projects.

For developers and coding agents, start with the job you need to finish:

| Your task | Start here |
| --- | --- |
| Turn a brief into an agent application | [NodeKit's first-run guide](https://github.com/HomenShum/NodeKit/blob/main/START_HERE.md) |
| Find the repository that owns a capability | [NodeKit's repository directory](https://github.com/HomenShum/NodeKit#repository-directory) |
| Make a branch understandable to the next developer or agent | [BetterPRHandoff](https://github.com/HomenShum/BetterPRHandoff) |

Use each project's own setup, agent instructions and evidence limits before editing.
These links help you choose a starting point; they do not certify every project's readiness.

### The method

**[Proof-Driven Development](https://github.com/HomenShum/proof-driven-development)** rests on three rules:

1. **Default FAIL.** Every criterion starts `false`. The agent cannot mark it passing without opening the evidence first.
2. **The proof must be able to fail.** If the behavior broke tomorrow, would this check turn red? If not, it is decoration.
3. **The judge never built it.** The grader gets a fresh context and no write tools.

Rule 2 is the one most systems skip. It is also the one that finds fake evidence.

### Where the method came from

| Context | What I built | Result |
| --- | --- | --- |
| Meta Product Quality &amp; Experience (embedded via Tests Assured) | Planted-bug evaluation for an agentic QA platform | **1.00 precision, 0.80 recall, 0.89 F1**; rerun cost **&minus;98%** |
| JPMorgan Commercial Banking | Agentic-RAG diligence over 100,000+ documents, human review preserved | Prospecting **4 hr to 15&ndash;30 min**; a 2,000-company analysis **3 weeks to under 15 min** |
| AWS DeepRacer, JPMorgan Palo Alto team | Reward-function and race-line optimization | Lap time **23.260 s to 18.121 s** (theoretical line optimum: 19.673 s) |

Rule 2 is not theory. Planted bugs are how I learned that a passing check often proves nothing.

### The system, in layers

| Layer | Repo |
| --- | --- |
| **Doctrine** | [proof-driven-development](https://github.com/HomenShum/proof-driven-development) |
| **Reference implementation** | [NodeProof](https://github.com/HomenShum/NodeProof) &mdash; executable proof gates that block unsupported completion claims |
| **Components** | [NodeRL](https://github.com/HomenShum/NodeRL) (task evaluation) &middot; [NodeTrace](https://github.com/HomenShum/NodeTrace) (surface to span) &middot; [NodeMem](https://github.com/HomenShum/NodeMem) (memory gates) &middot; [agentic-ui-qa](https://github.com/HomenShum/agentic-ui-qa) (artifact-only completion) &middot; [AgentRedteam](https://github.com/HomenShum/AgentRedteam) |
| **Instruments** | [FeatureClipStudio](https://github.com/HomenShum/FeatureClipStudio) (walkthrough clips as reproducible proof media) &middot; [NodeAgent](https://github.com/HomenShum/NodeAgent) (the distilled core, with its public conformance suite) |
| **Applications** | [NodeRoom](https://github.com/HomenShum/NodeRoom) &mdash; **the flagship**: a live human-agent workspace, in production at [noderoom.live](https://noderoom.live) &middot; [NodeBenchAI](https://github.com/HomenShum/NodeBenchAI) (entity intelligence, live at [nodebenchai.com](https://nodebenchai.com)) &middot; [NodeVoice](https://github.com/HomenShum/NodeVoice) (shared-state voice rooms) |

One idea. The rest are parts of it. If you only open two: the doctrine page, then NodeRoom &mdash; the method and the thing it built.

### Selected projects

<p align="center">
<a href="https://github.com/HomenShum/NodeRoom"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/NodeRoom-dark.svg"><img alt="NodeRoom: Humans and agents edit one room together, without clobbering each other." src="assets/cards/NodeRoom-light.svg" width="49%"></picture></a>
<a href="https://github.com/HomenShum/NodeBenchAI"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/NodeBenchAI-dark.svg"><img alt="NodeBench AI: Entity intelligence for any company, market, or question." src="assets/cards/NodeBenchAI-light.svg" width="49%"></picture></a>
<a href="https://github.com/HomenShum/NodeAgent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/NodeAgent-dark.svg"><img alt="NodeAgent: The room asks. The agent answers — with sources, a model, and a memo." src="assets/cards/NodeAgent-light.svg" width="49%"></picture></a>
<a href="https://github.com/HomenShum/NodeProof"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/NodeProof-dark.svg"><img alt="NodeProof: Runs your gate on coding-agent work and records the verdict." src="assets/cards/NodeProof-light.svg" width="49%"></picture></a>
<a href="https://github.com/HomenShum/NodeVoice"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/NodeVoice-dark.svg"><img alt="NodeVoice: Shared state for voice agents that speak in the same room." src="assets/cards/NodeVoice-light.svg" width="49%"></picture></a>
<a href="https://github.com/HomenShum/FeatureClipStudio"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cards/FeatureClipStudio-dark.svg"><img alt="FeatureClipStudio: Turn live product flows into storyboarded proof clips." src="assets/cards/FeatureClipStudio-light.svg" width="49%"></picture></a>
</p>

<p align="center"><a href="https://homenshum.github.io/"><b>All 19 projects, grouped by layer →</b></a></p>

### Background

3.5 years inside JPMorgan commercial banking: credit underwriting, covenant analysis, and startup banking. 72 credit transactions, roughly $800M in aggregate exposure, 270 financial models. Then I became the engineer who builds the AI that automates that work.

The role this points at is **forward-deployed / applied AI engineering**: strongest where regulated, document-heavy workflows need agents somebody can actually check.

### Contact

[LinkedIn](https://linkedin.com/in/homen-shum) &middot; [nodebenchai.com](https://nodebenchai.com) &middot; hshum2018@gmail.com

---

<sub><b>Feedback wanted.</b> Rule 2 does not scale by hand. Breaking each behavior on purpose is cheap for three checks and expensive for three hundred. If you have solved this for agent workflows, I want to hear how.</sub>
