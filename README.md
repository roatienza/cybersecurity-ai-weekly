# Cybersecurity × AI Weekly

A weekly digest of what matters at the intersection of **cybersecurity and artificial intelligence** — news, product announcements, research papers, open-source projects, and open problems.

Maintained by [@roatienza](https://github.com/roatienza). New edition every Monday.

**Latest edition: [Week 50 — Dec 7–13, 2026](issues/2026-W50-dec-07-13.md)**

**Table of contents** (latest first):

| # | Edition | Week | Highlights |
|---|---------|------|------------|
| 1 | [Week 50 — Dec 7–13, 2026](issues/2026-W50-dec-07-13.md) | Dec 7–13, 2026 | NemesIIS exploited within hours; Artex AI framework hits 80+ US gov systems; Anthropic cryptanalysis ban + cryptographers' letter; Cyera $1B, Runlayer $90M |
| 2 | [Week 49 — Nov 30–Dec 6, 2026](issues/2026-W49-nov-30-dec-06.md) | Nov 30–Dec 6, 2026 | Cairn siege on Perplexity; OpenAI+Anthropic crypto findings; agent governance products (Akamai, Nvidia); MCP security wave |
| 3 | [Week 48 — Nov 23–30, 2026](issues/2026-W48-nov-23-30.md) | Nov 23–30, 2026 | CrowdStrike $43.9B Zscaler buy; Cisco×OpenAI Shirudo; College Board breach; Iris cyber-misuse monitors; MCP schema drift |
| 4 | [Week 47 — Nov 16–23, 2026](issues/2026-W47-nov-16-23.md) | Nov 16–23, 2026 | GTIG exploit_agent; EC ARTEx breach; Cairn zero-day; MAI Cyber 2 Flash; Applied Compute $4.5B |
| 5 | [Week 46 — Nov 9–16, 2026](issues/2026-W46-nov-09-16.md) | Nov 9–16, 2026 | FBI ARTEx flash alert; Claude Fable/Mythos 5.2; Cisco AI Defense × Mythos; Cloudflare agentic-web; CHECKMATE/HPTSA |

**[Week 50 — Dec 7–13, 2026](issues/2026-W50-dec-07-13.md)**: An AI-driven attack wave hit 80+ US government systems, a national payment network and three insurers — with the Artex agentic offensive framework exploiting Microsoft's NemesIIS flaw within hours of the patch. Anthropic banned Claude from developing cryptanalysis; cryptographers publicly objected. Cyera raised $1B at $20B.

**[Week 49 — Nov 30–Dec 6, 2026](issues/2026-W49-nov-30-dec-06.md)**: A suspected autonomous agent hacked an AWS decoy in under 13 minutes, and Perplexity published the full post-mortem of a two-week AI-agent siege. OpenAI and Anthropic confirmed their models found cryptography flaws. Agent governance became a product category.

---

# Week 48 — Nov 23–30, 2026

## 🔴 Top story: The platform era arrives — CrowdStrike to buy Zscaler for $43.9B, and Cisco × OpenAI ship Shirudo

Two announcements in the same week bookend the AI-security stack: one consolidates the market, the other open-sources a machine-speed defense primitive.

- **CrowdStrike to acquire Zscaler for $43.9B (all-stock, announced Nov 23).** The largest cybersecurity deal ever. CrowdStrike gets network security and zero trust (Zscaler's ~8,000 customers, many not yet Falcon customers) to sit beside endpoint, identity and data security — over $10B of combined recurring revenue. Both companies framed the deal around the same thesis: **securing AI agent connections** — the traffic that agents generate needs the same device+network joint visibility that human traffic got from SASE ([Help Net Security](https://www.helpnetsecurity.com/2026/11/23/crowdstrike-zscaler-43-9-billion-acquisition/), [CRN](https://www.crn.com/news/security/2026/crowdstrike-zscaler-deal-is-a-defining-moment-for-cybersecurity-market-partners), [Forbes](https://www.forbes.com/sites/jonmarkman/2026/11/24/crowdstrike-buys-zscaler-for-44-billion-to-combine-device-and-network-data/)). Talks had leaked via Bloomberg on Nov 20 ([Unite.AI](https://www.unite.ai/crowdstrike-reportedly-in-talks-to-acquire-ai-security-partner-zscaler/)). Coming a week after Palo Alto's $4.5B Applied Compute buy, the consolidation logic is explicit: buy the platform, bolt on AI.
- **Cisco and OpenAI launch Shirudo (Nov 23).** An open-source project that lets a Linux system **defend itself at machine speed while a patch is still pending**: eBPF-based runtime sensors feed an AI agent, which generates narrow, temporary exploit-protection "shields" for the vulnerable code path — no reboot, no waiting for the vendor. Demoed against Java4Shell, the CISA-flagged Java flaw AI researchers found-and-exploited in three hours earlier this month ([SiliconANGLE](https://siliconangle.com/2026/11/23/cisco-and-openai-launch-shirudo-an-open-source-infrastructure-shield-to-protect-against-ai-driven-cyberattacks/), [Bleeping Computer](https://www.bleepingcomputer.com/news/security/new-shirudo-tool-uses-ai-to-shield-unpatched-linux-systems-from-exploits/), [SecurityWeek](https://www.securityweek.com/openai-cisco-unveil-open-source-tool-to-shield-unpatched-linux-systems/)).

**Why it matters:** Week 47 established that autonomous offense is real (GTIG, EC, Cairn). Week 48 is the first structured response at both layers: market consolidation to deliver integrated defense at scale, and an open-source, patch-window-shrinking runtime defense built by a hyperscaler AI lab and the networking incumbent. The disclose→patch→exploit race now has a machine-speed answer on the defensive side too.

## 📊 The week's other top items

- **College Board breach confirmed (Nov 29):** unauthorized password changes reported by students over Thanksgiving led the company to confirm a data breach ([Bleeping Computer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)).
- **CrowdStrike crosses $1B in cloud-security ARR** (reported Dec 1) — context for why it can spend $43.9B, and a marker for how fast cloud security has grown inside the Falcon platform ([Motley Fool via Yahoo](https://finance.yahoo.com/markets/stocks/articles/why-crowdstrike-stock-rocketed-higher-004824542.html)).
- **Anthropic delays its next frontier model for safety work** (reported Dec 1) — the first visible instance of a frontier lab slipping a release calendar explicitly for safety hardening; relevant to security teams planning around model-upgrade windows ([PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/anthropic-postpones-new-ai-model-to-make-safety-enhancements/)).

## 💰 Deals & market

- **CrowdStrike–Zscaler, $43.9B, all-stock** (see top story). Redraws the platform map: CrowdStrike+Zscaler vs. Palo Alto+Applied Compute, with Microsoft's MAI/Perception stack as the third pole. Partners call it a "defining moment" for the market ([CRN](https://www.crn.com/news/security/2026/crowdstrike-zscaler-deal-is-a-defining-moment-for-cybersecurity-market-partners)).
- Watch for regulatory review: an all-stock deal of this size in a "national-security-adjacent" market invites CFIUS/DOJ attention into 2027.

## 📄 Research & papers (arXiv, week of Nov 23–30)

- **Monitoring Activations for Real-Time Detection of Cyber Misuse** ([arXiv:2611.37857](https://arxiv.org/abs/2611.37857)) — the "Iris Cyber Prob" monitors: activation-level monitors catch cyber misuse by an LLM agent in real time without running a second LLM over every step. Directly relevant to Week 47's accountability problem — cheap runtime oversight of dual-use cyber agents.
- **Security Fix Dynamics: the Case of the Linux Kernel** ([arXiv:2611.41856](https://arxiv.org/abs/2611.41856)) — measures how AI tooling changed vulnerability discovery/fix rates in the kernel in 2026, after a stable 2018–2025 baseline. Early empirical evidence for the "AI destabilized the patch pipeline" hypothesis this digest has been tracking.
- **Can AI Agents Find Flaws in Cryptographic Proofs?** ([arXiv:2611.38656](https://arxiv.org/abs/2611.38656)) — A0: agents audit cryptographic proofs where no crash-oracle exists; reward engineering turns expert judgment into a training signal. Moves agent vuln-finding from memory-safe code into math.
- **Agent-Targeted Cloaking on the Web** ([arXiv:2611.38549](https://arxiv.org/abs/2611.38549)) — sites can serve agents different content than users see; the paper systematizes how agents can be steered or denied, an inference-time trust gap nobody's product surface covers yet.
- **SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority** ([arXiv:2611.30750](https://arxiv.org/abs/2611.30750)) — of 8 surveyed MCP clients/scanners, none re-approves a tool whose JSON schema quietly gains power; non-amplification defined formally with a Coq proof. Supply-chain risk for the MCP ecosystem specifically.
- **Intent-Conditioned Argument Mediation for Tool-Using LLM Agents** ([arXiv:2611.30745](https://arxiv.org/abs/2611.30745)) — blocks tool calls whose arguments are *valid but never requested by the user* — the trusted-but-unauthorized hole left by provenance-only defenses.
- **ZKCache: Cache Side-Channel Attacks on Zero-Knowledge Machine Learning** ([arXiv:2611.39602](https://arxiv.org/abs/2611.39602)) — proof generation leaks model secrets via memory-access patterns; zero-knowledge protects the transcript, not the prover. New attack surface for confidential-model-as-a-service.
- **Task-Completion Attacks on Video LLMs (ISC-G)** ([arXiv:2611.39624](https://arxiv.org/abs/2611.39624)) — internal safety collapse migrates to video: harmful queries hidden as data fields of benign record frames. Multimodal request-form safety training is not holding.
- **RRC Ping-Pong: Pre-Authentication DoS Loops in 4G/5G** ([arXiv:2611.37545](https://arxiv.org/abs/2611.37545)) — one fake base station can pin real phones in signaling loops; vendor-specific hardening (retry budgets) makes the flaw non-uniform. Critical-infrastructure availability.
- **When Developers Build Security Tools for Themselves** ([arXiv:2611.36213](https://arxiv.org/abs/2611.36213)) — 196 discussions + 998 GitHub Actions security actions: requirements are routinely misimplemented even by experts, quantifying the trust we place in the automation supply chain.

## 🛠 Projects & tools

- **Shirudo** (Cisco × OpenAI, open source) — eBPF + AI-generated runtime exploit shields for unpatched Linux (see top story). The first mainstream open-source project to make "patch window" defense an agent task.
- **Iris Cyber Prob monitors** (research, above) — activation-based misuse monitors are the plausible open-source follow-on to vendor agent-governance products (Perception, AgentSense, ANS).
- **ARTEx/Cairn exposure persists** — publicly accessible pentest-agent servers remain findable on the web; Week 47's note stands, and the EC breach keeps raising the cost of leaving one exposed.

## 🪤 Open problems this week

1. **The patch window is now a defense product.** Shirudo makes "protect until patched" a shippable artifact — but AI-generated shields are themselves code that can be wrong. Who audits the shield? (Same accountability gap as autonomous triage from Week 47.)
2. **MCP/tool-scope drift has no lifecycle.** SchemaCaps shows approval is a one-time event in every major client while tools keep changing. Re-approval-on-change is an obvious fix no client ships.
3. **Agent-facing web is diverging from user-facing web.** Agent-targeted cloaking means what an agent "read" may not be what its user would have seen — forensics, compliance and liability all lean on an assumption the web no longer guarantees.
4. **Consolidation vs. heterogeneity.** CrowdStrike–Zscaler and Palo Alto–Applied Compute both bet on one integrated platform; meanwhile runtime agent security (Perception, AgentSense, ANS, Iris-style monitors) is splintering into incompatible architectures. The industry is concentrating and fragmenting at the same time.

## 📌 What to watch

- Regulatory review of CrowdStrike–Zscaler: does the largest security deal ever clear antitrust scrutiny untouched?
- Shirudo adoption: does an eBPF+LLM shield become a standard pre-patch control, or stay a demo? Watch for the first third-party audit of a generated shield.
- Whether the Linux-kernel fix-rate study (arXiv:2611.41856) gets replicated on other ecosystems — it is the first quantitative test of "AI changed patching."
- Anthropic's delayed model: the security community's read on what "safety hardening" means for cyber capabilities in practice.

---

# Week 47 — Nov 16–23, 2026

## 🔴 Top story: Google confirms the first observed fully autonomous AI attack chain — and the EU Commission falls to ARTEx

Two events the same week moved the "agentic offense" debate from forecast to fact:

- **Google GTIG: `exploit_agent` ran discovery → exploitation with no human in the loop.** Google Threat Intelligence Group reported (Nov 17) the first observed use of an AI framework to automate *both* vulnerability discovery and exploitation end-to-end. Found on an exposed staging server, `exploit_agent` diffed patched vs. unpatched web-app code, generated working exploits, executed them, and stored victim data plus webshell/recon scripts — with targeting hints at French media and education. GTIG also observed APT and cybercrime groups adopting multi-agent frameworks (**Artex, Cairn, CyberStrikeAI**) and warns **fully autonomous agentic attacks are ~3 months away** ([SecurityWeek](https://www.securityweek.com/ai-framework-autonomously-weaponized-flaws-in-real-attacks-google-says/), [Help Net Security](https://www.helpnetsecurity.com/2026/11/17/ai-powered-cyberattacks-gtig-report/), [CPO Magazine](https://www.cpomagazine.com/cyber-security/google-expect-autonomous-ai-cyber-attacks-from-criminal-groups-within-three-months/)).
- **European Commission breached via ARTEx.** The EU executive confirmed (Nov 19) an AI-assisted cyberattack on internal HR and medical-reimbursement systems in late October — several applications disrupted for ~10 days, staff personal data possibly exposed. Attribution points to the same open-source ARTEx framework the FBI flash-alerted on in Week 46. "No one is immune," an EC spokesperson said ([The Register](https://www.theregister.com/cyber-crime/2026/11/19/european_commission_scrambles_to_contain_ai_assisted_cyberattack/5311103), [CSO Online](https://www.csoonline.com/article/4251068/european-commission-hr-hit-by-cyber-attack.html), [Computer Weekly](https://www.computerweekly.com/news/366654974/AI-red-team-tool-Artex-likely-behind-cyber-attack-on-EU-body)).
- **China-linked actors used Cairn to find a zero-day.** Amazon's Threat Intelligence team disclosed (Nov 20) that attackers used the open-source autonomous pentest framework **Cairn** against East Asian universities, apparently discovering a previously unknown vulnerability and taking over a server. An exposed Cairn instance with Simplified-Chinese prompts and China Standard Time timestamps revealed the operator's playbook — a rare direct look inside an agentic attack campaign. Amazon's message to defenders: **automate, or lose the speed race** ([The Record](https://therecord.media/amazon-research-cairn-ai-university-attacks-possible-zero-day), [Bleeping Computer](https://www.bleepingcomputer.com/news/security/hackers-use-autonomous-ai-tool-cairn-to-find-zero-day-take-over-server/)).

**Why it matters:** three independent confirmations in one week (Google, EU, Amazon) that open-weight frameworks + any capable LLM now execute real, unattended intrusion chains. The capability is in the harness, not the weights — and the harnesses are on GitHub.

## 📊 The week's other top items

- **Cyber insurance repricing:** Marsh data (Nov 17) shows cyber insurance costs jumping **~10%** as AI-accelerated attacks drive reported incidents up — one of the first hard market-priced signals of AI's attack impact ([PYMNTS](https://www.pymnts.com/cybersecurity/2026/cyber-insurance-costs-to-jump-10percent-amid-rising-ai-attacks/), [Insurance Journal](https://www.insurancejournal.com/news/national/2026/11/17/892881.htm)).
- **ZeroFox 2027 Threat Forecast (Nov 18):** predicts agentic AI + closed criminal networks as the defining cybercrime pattern of 2027 — faster attacks, better evasion, more automation as law-enforcement pressure pushes operations underground ([press release](https://markets.businessinsider.com/news/stocks/zerofox-2027-threat-forecast-report-signals-an-era-of-cybercrime-marked-by-the-rise-of-agentic-ai-and-closed-criminal-networks-1036778999)).
- **Fortune, "just the opening chapter" (Nov 18):** top cyber experts warn the US is structurally under-prepared for machine-speed offense; Secretary Rubio's "not under systemic attack" framing is challenged by the bug/patch data.

## 🏢 Microsoft Ignite 2026 — security gets its own models

- **MAI Cyber 2 Flash** (Nov 17–18): Microsoft shipped specialized cybersecurity and coding models (7 new MAI models total), matching Claude/GPT on domain benchmarks at lower cost — the first hyperscaler to productize a dedicated frontier *cyber defense* model ([Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/), [PYMNTS](https://www.pymnts.com/news/artificial-intelligence/2026/microsoft-introduces-new-models-to-cut-the-cost-of-ai-coding-and-cybersecurity/)).
- **Microsoft Perception** is now generally available (Nov 17–18): AI agents that detect, investigate, and fix threats — Microsoft's answer to autonomous defense, tightly coupled to Defender/Sentinel/Entra Agent ID ([blog](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/)).
- **AI Agent Audit Standards initiative (Nov 18):** a transparency framework for auditing agent actions — though critics note it launched with **no published spec, log format, or deadline** ([Tech Times](https://www.techtimes.com/articles/330991/20261118/microsoft-unveils-ai-agent-audit-standards-initiative-no-spec-log-format-deadline.htm)).
- **Cato Networks AgentSense (Nov 17):** runtime security that stops harmful agent actions *before execution* by tracing how untrusted content (indirect prompt injection) steers an agent's workflow — valid credentials no longer imply safe behavior. Backed by a $10,000 adversarial challenge ([Unite.AI](https://www.unite.ai/cato-networks-agentsense-ai-agent-runtime-security/)).
- **Menlo Security (Nov 19):** CEO Bill Robbins doubles down on securing AI agents and employee AI usage — "the opportunity has never been bigger" ([CRN](https://www.crn.com/news/security/2026/menlo-security-ceo-bill-robbins-on-agentic-security-push-the-opportunity-has-never-been-bigger)).

## 💰 Deals & market

- **Palo Alto Networks acquires Applied Compute for $4.5B (all-stock, Nov 18).** A barely two-year-old startup founded by ex-OpenAI researchers (23-year-old CEO Yash Patil) building post-training and inference infrastructure for open-weight models. Security's largest player is buying model-training capability, not a security product — a structural bet that frontier-adjacent AI becomes part of the platform ([SiliconANGLE](https://siliconangle.com/2026/11/18/palo-alto-networks-bets-4-5b-on-ai-startup-applied-compute-as-earnings-top-forecasts/), [Help Net Security](https://www.helpnetsecurity.com/2026/11/19/palo-alto-networks-acquires-applied-compute/)).
- Context: 2026 is on pace for a record cybersecurity M&A year driven by the AI scramble ([Dark Reading](https://www.darkreading.com/cybersecurity-analytics/ai-scramble-cybersecurity-ma-boom)); OpenAI reportedly floated $5B+ for interpretability lab Goodfire before talks fizzled.

## 📄 Research & papers (arXiv, week of Nov 16–22)

- **SoK: Assessing the Evolution of LLM Capability in Software Vulnerability Research** ([arXiv:2611.26601](https://arxiv.org/abs/2611.26601)) — introduces an autonomy-scale framework (modeled on driving-automation levels) to rate vendor and researcher claims about LLM vuln-finding, qualified by correctness and availability. The first serious attempt to normalize the hype vs. reality gap this digest keeps flagging.
- **SCARVA** ([arXiv:2611.26218](https://arxiv.org/abs/2611.26218)) — multi-agent supply-chain vulnerability assessment: an ANALYST agent does security assessment while SCARVA records every tool call, file access and web request; independent JUDGE agents produce evidence-backed verdicts. Best analyst (Qwen 3.8) hits 82% balanced accuracy; Claude Opus 5.5 agrees with human annotators on 94% of claim checks.
- **Origin** (arXiv 2611.26xxx) — backtracking tool for agent security incidents: maps trajectory logs to application-level compromise entry points via a cross-layer dependency graph, closing the semantic gap that stalls real-world agent-incident forensics.
- **GEOHunter** ([arXiv:2611.26564](https://arxiv.org/abs/2611.26564)) — maps a generative-engine-optimization (GEO) manipulation network: 1,985 accounts, 466K inferred promotional placements, and 4.5–20% of cited pages in nine generative engines attributable to one paid-content operation. Prompt-injection-adjacent risk for LLM answers in medicine and finance.
- **DailySafe** (arXiv 2611.26298) — benchmark for dynamic safety awareness in everyday multi-turn multimodal interactions: goes beyond isolated harmful-request tests toward risks that emerge as ordinary tasks unfold.
- **PhantoMasq** (arXiv 2611.26xxx) — GNN-based detection of CAN-bus masquerade attacks in vehicles/industrial systems, modeling message-sequence graphs with statistical signal features.
- **ChronoPatch** (arXiv 2611.26117) — black-box energy/latency attacks on vision-language models: weaponizing autoregressive response length as a denial-of-service surface against inference services.

## 🛠 Projects & tools

- **GitHub × Microsoft Codename MDASH pilot (Nov 17):** AI triage of 9,791 raw findings → 99 human-reviewed private reports → **55 fixes shipped across AutoGPT, Caddy, Express, FastMCP, ImageMagick and Netty**. The funnel — AI breadth plus human depth — is the working template for AI-driven disclosure at scale. GitHub's own caveat: expert review capacity doesn't yet scale ([Unite.AI](https://www.unite.ai/github-pilot-turns-ai-security-findings-into-55-open-source-fixes/)).
- **Agent Name Service (ANS)** is live at the Linux Foundation (Nov 10) — DNS-style identity for AI agents; the standards-based complement to Week 46's agent-identity theme ([Unite.AI](https://www.unite.ai/linux-foundation-launches-agent-name-service-for-ai-agent-identity/)).
- **ARTEx/Cairn exposure continues:** hundreds of publicly accessible pentest-agent servers remain exposed to the web — each one is both a staging ground and a telemetry gift for defenders ([TechCrunch](https://www.msn.com/en-us/technology/artificial-intelligence/hundreds-of-artex-ai-hacking-tools-found-publicly-exposed-to-the-web/ar-AA2gTWnU)).

## 🪤 Open problems this week

1. **The defense mandate is now explicit.** Amazon's "defenders must automate" and Microsoft's autonomous-defense GA are the same conclusion: human-speed triage cannot survive machine-speed offense. The open question is Week 46's #1 — accountability when an agent isolates production.
2. **Zero-days found by agents are now confirmed in the wild** (Cairn, universities). Bug-bounty economics, patch SLAs and disclosure norms all assume humans find bugs. None of that machinery is calibrated for a framework that diffs patches and ships exploits overnight.
3. **Runtime agent security has no standard.** AgentSense (Cato), Perception (Microsoft), Agent ID (Entra) and ANS (Linux Foundation) attack the same problem — can an agent be trusted to act — with four incompatible architectures. Expect a land-grab year.
4. **Benchmark inflation vs. autonomy reality.** The new SoK framework shows vendor claims are scattered and incomparable. Without a shared autonomy scale, boards and buyers cannot tell a Level-2 copilot from a Level-4 autonomous operator.

## 📌 What to watch

- Whether GTIG's "~3 months" to fully autonomous criminal attacks ages as a forecast or an underestimate — the Cairn zero-day suggests it may be conservative.
- Palo Alto's integration of Applied Compute: first sign of a security vendor fielding its own post-trained frontier model.
- Microsoft's Agent Audit Standards: does a concrete spec land, or does the community standardize on ANS first?

---

## Prelude: A Short History & State of the Art

*How we got here — from scripted fuzzers to autonomous hacking agents, and where the frontier stands as of November 2026.*

### Timeline

| Year | Milestone |
|------|-----------|
| 1998–2010 | Scripted security tooling: Nessus, Metasploit, fuzzers. Automation = signatures + rules. |
| 2014–2016 | Machine learning enters the SOC: anomaly detection, malware classification (e.g., DNN-based static analysis). Mostly supervised, mostly brittle. |
| 2016 | DARPA **Cyber Grand Challenge** — the first autonomous systems (Mayhem, Xandra) find, exploit, and patch vulnerabilities in a live competition. Proof that closed-loop offensive/defensive automation is possible. |
| 2018–2022 | Transformers arrive. Security applications: log anomaly detection, phishing detection, code-vulnerability scanners (e.g., Devign, VulDeePecker line of work). Still perception/classification, not agency. |
| 2023 | LLM agents get tools. Early CTF agents; GPT-4 shows exploit-writing ability. Security community splits between "this changes everything" and "hype." |
| 2024 | The landmark results: **Fang et al.** show GPT-4 exploits **87% of one-day CVEs** with advisory text in context; **HPTSA** demonstrates multi-agent zero-day exploitation with hierarchical planning; **EnIGMA** shows tooling matters as much as the model. Offensive capability becomes reproducible in academia. |
| 2025 | Commercialization: AI pentest copilots ship from every major vendor; agentic frameworks (Claude Code, Codex-class agents) make bespoke attack harnesses a weekend project. Defenders respond with AI-SOC products, agent governance frameworks. First large-scale abuse of leaked/open agent harnesses observed in the wild. |
| 2026 | **The inflection year.** ARTEx (open-source autonomous pentest framework) is weaponized at scale — FBI flash alert, ConnectWise supply-chain compromise, attacks on South Korean finance. Anthropic ships a dedicated cybersecurity model line (Mythos); OpenAI's models find a critical PHP flaw affecting ~70% of the web faster than coordinated patching can respond; Cloudflare rebuilds edge defense around an internet where bots are the majority of traffic. Regulators (FTC) and courts enter the picture. |

### State of the art (Nov 2026)

**Offense.** The frontier is *autonomous multi-phase intrusion*: plain-language goal → agent-driven recon → exploitation → lateral movement → exfiltration, with the human supplying intent rather than technique. Current systems (ARTEx and its ~45 analogs, academic systems like HPTSA/CHECKMATE) are strong at breadth — chaining known techniques across large attack surfaces — and weak at depth: novel exploit development and stealth still largely require humans. The FBI's "noisy" characterization of ARTEx is the tell: today's agents are fast, not subtle.

**Defense.** Three layers are emerging:
1. **AI-assisted SOC** (mature): LLM triage, alert correlation, copilot-style investigation. Everywhere, incrementally useful.
2. **AI red-teaming** (rapidly maturing): frontier models (Claude Mythos in Cisco AI Defense) running continuous adaptive attack simulation against products and networks.
3. **Agent security** (nascent, the growth category): detection-and-response *for* AI agents (CrowdStrike AIDR, kill switches), agent identity and authorization (Microsoft Entra Agent ID, Cloudflare/IMDA standards work), and bot-vs-agent discrimination at the edge (Cloudflare Precursor).

**The core tension.** The same capability curve serves both sides. Anthropic shipping a model explicitly better at *finding vulnerabilities* is simultaneously the best defensive product announcement of the quarter and — per ARTEx's architecture — a drop-in brain for an offensive harness. Policy responses are diverging: labs gate the most capable models (Mythos v1's restricted rollout), governments issue flash alerts, advocacy groups sue to freeze development, and the FTC probes safety claims. None of these slows the open-source diffusion, as ARTEx's forks demonstrate.

**What to watch next.**
- Autonomous *defensive* response shipping with real accountability (who is liable when the agent isolates production?).
- Agent-to-agent trust standards (identity, attestation, payments) hardening into actual RFCs/products.
- The first demonstrated machine-speed defense that beats a machine-speed offense end-to-end — the metric that will define 2027.

---

## Archives

| # | Edition | Week | Highlights |
|---|---------|------|------------|
| 1 | [Week 47 — Nov 16–23, 2026](issues/2026-W47-nov-16-23.md) | Nov 16–23, 2026 | GTIG exploit_agent (first autonomous AI attack chain); EC ARTEx breach; Amazon: Cairn zero-day vs universities; MAI Cyber 2 Flash @ Ignite; Palo Alto buys Applied Compute $4.5B |
| 2 | [Week 46 — Nov 9–16, 2026](issues/2026-W46-nov-09-16.md) | Nov 9–16, 2026 | FBI ARTEx flash alert; Claude Fable/Mythos 5.2; Cisco AI Defense × Mythos; Cloudflare agentic-web strategy; CHECKMATE/HPTSA research |

## Contributing

PRs welcome. Suggest items via issue with: **link, one-line summary, category** (news / product / paper / project / open problem).

## License

MIT — see [LICENSE](LICENSE).
