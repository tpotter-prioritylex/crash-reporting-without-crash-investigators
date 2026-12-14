# 11. Novelty

Current as of December 4, 2026, unless a later check date is given.

## Summary

The core idea of an independent safety board for algorithms, modeled on the NTSB and possibly outside government, is a decade old: Shneiderman proposed a "National Algorithms Safety Board" in 2016 with power only to investigate. Since then, think tanks have proposed public and citizen reporting to an independent entity (CSET, FAS, CLTR, all 2024), a student policy brief proposed a federal investigation authority with evidentiary privilege and immunized voluntary reports (VAISI, April 2026), and two 2026 federal bills would create investigation boards (S.5541 and H.R. 11046, the ROOT CAUSE Act); S.5541 would let affected organizations supply facts and report near misses confidentially, and the text of H.R. 11046 had not been published as of December 9, 2026. Recent papers supply pieces of the method: graded attribution for multi-agent systems (HANSARD), a privilege-protected incident channel inside firms ("Architecting Candor"), and a call for regulators to commission independent investigations and for philanthropic funders to build investigation teams (GovAI). Among the bodies, bills and papers reviewed, none describes an operating, non-government body that takes confidential reports from the organizations an AI agent reached, investigates without needing the developer's invitation, and grades causality on a published scale. What the proposal adds is therefore a specific combination and an operating pilot, not the concept of an AI safety board.

## Key figures

| Claim | Figure | Date | Source | Status |
|---|---|---|---|---|
| NTSB-style algorithm board proposed, possibly outside government | "National Algorithms Safety Board," investigation only, no regulatory authority; could be initiated by industry | Nov 29, 2016 | [Shneiderman, PNAS](https://doi.org/10.1073/pnas.1618211113) | VERIFIED (full text read Dec 9, 2026) |
| Independent investigation of an agent incident has been published once, after the developer's invitation | METR with a Redwood Research contractor; six days on site; scope agreed with OpenAI; OpenAI reviewed the draft | Aug 26, 2026 | [METR report](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/); details in [01-incidents.md](01-incidents.md) | VERIFIED (full page read Dec 9, 2026) |
| Largest public agent-incident register takes only links to public reports | 138 incidents from 398 sources | Page dated Dec 10, 2026 (checked Dec 9, America/Denver) | [Experiment Empire](https://www.experimentempire.com/agent-incident-register) | VERIFIED |
| Federal bills that would create AI-related investigation boards | S.5541 (Markey) and H.R. 11046 (Luttrell; reported as the ROOT CAUSE Act); both still in committee | Introduced Sep 24 and Nov 17, 2026; status checked Dec 9, 2026 | govinfo bill status ([S.5541](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s5541.xml), [H.R. 11046](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr11046.xml)) | VERIFIED; H.R. 11046 text not yet published |
| Proposed federal AI investigation authority with privilege and immunized voluntary reports | 72-hour mandatory reports above a harm threshold; privilege on the 49 U.S.C. 1154(b) model; $75M a year initial authorization | Apr 4, 2026 | [VAISI brief](https://www.vaisi.org/research/ai-safety-investigation-act) | VERIFIED (read Dec 9, 2026) |
| Published causality scale for AI agent incidents on the WHO-UMC or Naranjo model | None found in the sources and searches listed below; nearest neighbor is HANSARD's graded attribution | Dec 9, 2026 | Search log in METHODS.md | Bounded absence finding |

## Findings

### Prior proposals and operating bodies

"Victim reports" means the body or proposal accepts reports from third parties an AI system harmed, as distinct from developer self-reports. "Attribution" means it assigns cause or responsibility to a system or developer.

**Proposals, bills and papers**

| Date | Who | Proposal | Victim reports | Investigation or attribution | Status |
|---|---|---|---|---|---|
| Nov 29, 2016 | [Shneiderman, PNAS](https://doi.org/10.1073/pnas.1618211113) | National Algorithms Safety Board on the NTSB model; "outside of any government agency"; an industry-led voluntary approach could start it | Not addressed | Retrospective investigation of accidents; no regulatory power | VERIFIED |
| 2021 | [Embí, JAMA Network Open](https://doi.org/10.1001/jamanetworkopen.2021.4622) | "Algorithmovigilance": pharmacovigilance-style monitoring of health AI | Not in abstract | Monitoring of effectiveness and equity | VERIFIED (abstract) |
| Mar 2024 | [Dixon and Frase, CSET](https://cset.georgetown.edu/publication/an-argument-for-hybrid-ai-incident-reporting/) | Hybrid mandatory, voluntary and citizen reporting to an independent external entity | Citizen reporting by the public, journalists and watchdog organizations | Notes transportation's investigative boards for root causes | VERIFIED |
| Jun 25, 2024 | [Croxton, Robusto, Thallam and Calidas, FAS](https://fas.org/publication/establishing-an-ai-incident-reporting-system/) | Voluntary national AI Incident Reporting Hub, likely at NIST, modeled on CVE and ASRS | Public and anonymous reports allowed | Pattern analysis; no formal cause finding described | VERIFIED (read through a summarizing fetch tool) |
| Jun 26, 2024 | [Shaffer Shane, CLTR](https://longtermresilience.org/post/ai-incident-reporting-addressing-a-gap-in-the-uks-regulation-of-ai) | UK central incident database run by government, with a scoped pilot drawing on AAIB, MHRA and ICO systems | Public and civil society reports proposed | Triage and root-cause investigation | VERIFIED (read through a summarizing fetch tool) |
| Mar 2025 | [Longpre et al.](https://doi.org/10.48550/arXiv.2503.16861) | Standardized third-party flaw reports, disclosure programs with safe harbors, coordination infrastructure | Flaw reports from researchers, not incident victims | No | VERIFIED (abstract) |
| Mar 2025 | [Ortega](https://doi.org/10.48550/arXiv.2503.19887) | Mandated national-security incident regime; providers notify a government agency | No | Agency involved in amending providers' procedures | VERIFIED (abstract) |
| 2025 | [Ezell, Roberts-Gaal and Chan, AIES](https://doi.org/10.1609/aies.v8i1.36596) | Incident analysis framework for agents: system, contextual and cognitive factors | Notes public data alone is insufficient | Causal-factor framework | VERIFIED (abstract) |
| Nov 2025 | [Wei and Heim](https://doi.org/10.48550/arXiv.2511.05914) | Seven-dimension design framework for incident reporting, including who submits and receives reports | Framework covers reporter identity; no specific victim channel | Post-reporting actions | VERIFIED (abstract) |
| Apr 4, 2026 | [Bradley and Ajwani, VAISI](https://www.vaisi.org/research/ai-safety-investigation-act) | Federal AI Safety Investigation Authority: subpoena, public database, findings privileged, voluntary reports immune | Mandatory reports from developers and deployers; voluntary channel described | Investigates where AI "contributes to" serious harm | VERIFIED |
| Jun 25, 2026 | Rep. Moran, H.R. 9477, AI Incident Reporting Act | Developer reports to Commerce; detail in [02-the-gap.md](02-the-gap.md) | No third-party channel | Secretary may investigate | VERIFIED |
| Jul 23, 2026 | Reps. Lieu and Moran, AI Kill Switch Act ([Politico, via Rep. Lieu](https://lieu.house.gov/media-center/in-the-news/house-ai-kill-switch-bill-unveiled-openai-hack-raises-alarms)) | Shutdown capability and incident reporting duties for large developers; DHS shutdown orders | None described | None described | SECONDARY (bill text and number not found) |
| Aug 23, 2026 | [Sardianos et al., HANSARD](https://doi.org/10.48550/arXiv.2608.22512) | Reference architecture for forensic readiness and runtime witnessing in multi-agent systems | No | Graded attribution: cause, responsibility and accountability reported separately, each capped by an evidentiary tier | VERIFIED (abstract) |
| Sep 16, 2026 | [LaRoche, Lawfare](https://www.lawfaremedia.org/article/the-forensic-gap-in-ai-safety-laws) | Add investigation and evidence preservation to state reporting laws; weighs auditors, a FINRA-style body and an FAA-style regulator | Not addressed | Investigation mechanism | VERIFIED |
| Sep 18, 2026 | [Kara, GovAI](https://www.governance.ai/research-paper/improving-frontier-ai-incident-reporting-regimes) | Near-miss reporting; independent investigations commissioned by a regulator; reliable agent attribution; evidence preservation; piloted safe harbors | Treats affected-organization reports as complementary but limited | Attribution duty placed on developers | VERIFIED (full PDF read Dec 9, 2026) |
| Sep 24, 2026 | Sen. Markey, S.5541, Cybersecurity and AI Board of Investigations Act | Five-member board; subpoenas; affected organizations may supply facts as parties; confidential near-miss reports in critical infrastructure; detail in [02-the-gap.md](02-the-gap.md) | Party input and near-miss reports only | Reviews without assigning legal fault | VERIFIED (bill text read Dec 9, 2026) |
| Sep 2026 | [Schueman, Asticou Island](https://www.asticouisland.com/governance/essays/the-notice-had-nowhere-to-land) | Mandatory notice channel with a named recipient that must act, and a register exposing non-reporting | Argues victims had no channel | No | VERIFIED |
| Oct 12, 2026 | [Turner, Scorah and Koch (op-ed)](https://www.lesswrong.com/posts/sSHbioPoHWtm4zuti) | Mandated independent evaluation and audits; whistleblower protection for people who cooperate with evaluators | No | No | VERIFIED |
| Nov 17, 2026 | Rep. Luttrell, H.R. 11046 ([Nextgov/FCW report](https://www.nextgov.com/policy/2026/11/bipartisan-bill-would-create-cyber-and-ai-review-board-amid-series-tech-outages/417299/)) | National Cyber and AI Investigations Board within CISA for significant cyber incidents, including those involving AI | Not stated in available material | Root causes and recommendations | Title and status VERIFIED; content SECONDARY |
| 2026 | [Celone et al., "Architecting Candor"](https://doi.org/10.2139/ssrn.7310079) | Three-channel "Safety Translation Layer" separating automatic factual records from counsel-directed, privileged investigation inside the firm; recommends legislation shielding incident reporting | No (firm-side) | Counsel-directed investigation and liability assessment | VERIFIED (abstract) |

**Operating bodies and services**

| Since | Who | What it does | Victim reports | Investigation or attribution | Status |
|---|---|---|---|---|---|
| 2020 | [AI Incident Database](https://incidentdatabase.ai/) ([McGregor, 2021](https://doi.org/10.1609/aaai.v35i17.17817)) | Public catalog of AI incidents | Accepts submissions, but its editorial guide limits it to publicly documented allegations and asks for a public URL | No investigation | VERIFIED (editorial guide read through a summarizing fetch tool, Dec 9, 2026) |
| Beta | [OECD AI Incidents Monitor](https://oecd.ai/en/incidents) | Automated monitor of incidents and hazards built from news articles (Event Registry data) | No submission route for affected parties described | AI-generated labels; no investigation described | VERIFIED (read through a summarizing fetch tool, Dec 9, 2026) |
| 2025 | [Vanderbilt VAMOS](https://www.vanderbilt.edu/valiant/2025/11/23/human-centered-design-of-an-artificial-intelligence-monitoring-system-the-vanderbilt-algorithmovigilance-monitoring-and-operations-system/) | Dashboards for a health system to monitor its AI tools ([Salwei et al., 2025](https://doi.org/10.1093/jamiaopen/ooaf136)) | Not described | Performance monitoring | SECONDARY (institutional summary read) |
| Aug 26, 2026 | [METR with Redwood Research](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) | Invited, unpaid investigation of agent behavior in the OpenAI and Hugging Face incident | No; scope set with the developer | Yes, as to agent behavior; not legal responsibility | VERIFIED |
| Sep 23, 2026 | [Transluce](https://transluce.org/agent-activity) | Forensics from public URL-scan data; linked some activity to agent swarms previously attributed to OpenAI; contacted OpenAI and three affected organizations | No intake described | Partial attribution from shared evidence | VERIFIED (read Dec 9, 2026) |
| Nov 30, 2026 | [CompanyScope (Janus Compliance)](https://companyscope.io/register/ai-agent-incident-disclosure-timelines) | Timelines of who was told, and when, for 15 agent incidents that reached third parties | No intake described | Records disclosure, not cause | VERIFIED (read Dec 9, 2026) |
| 2026 | [Experiment Empire](https://www.experimentempire.com/agent-incident-register) | Daily register of agent incidents with cause category, confidence score and failed-guardrail flags | Anyone may "send a link to a public report"; no confidential reports | Cause category, not causal proof | VERIFIED |
| 2026 | [Agent Risk (Phase Transitions)](https://agentrisk.phasetransitions.ai/incidents/hf-openai-2026/) | Incident profiles mapped to a failure-mode taxonomy | Not stated | Taxonomy mapping | VERIFIED (Dec 4, 2026) |

The state and EU reporting regimes, which require developer reports to authorities and impose no investigation duty, are covered in [02-the-gap.md](02-the-gap.md).

### Where the proposal overlaps with earlier work

These elements are not new and should be credited.

- **An NTSB-style board, including one outside government.** Shneiderman wrote in 2016 that the board "could be an independent board, outside of any government agency," with power only to investigate, and that an industry-led voluntary effort could start it. The NTSB analogy is now the explicit model for VAISI's authority, S.5541 and H.R. 11046, and for LaRoche's argument.
- **Reports from the public or third parties to an independent entity.** CSET (2024) proposed citizen reporting by the public, journalists and watchdog organizations; FAS (2024) proposed a hub accepting anonymous reports from anyone; CLTR (2024) proposed public reporting into a UK government database with root-cause investigation. All three are government-hosted proposals; none is operating.
- **Affected-organization input and confidentiality.** S.5541 would let "an organization affected by a matter" supply factual input to investigators, would create a voluntary, anonymized near-miss channel for critical-infrastructure sectors, and would bar voluntarily provided submissions from use in litigation. The bill text is summarized in [02-the-gap.md](02-the-gap.md).
- **Privilege and immunity.** VAISI's brief makes findings privileged on the 49 U.S.C. 1154(b) model and gives voluntary reports full immunity on the ASRS model. "Architecting Candor" proposes a counsel-directed privilege channel inside the firm, drawing on aviation and healthcare, and recommends legislation shielding incident reporting. Privilege law is analyzed in [05-legal-issues.md](05-legal-issues.md).
- **Graded attribution.** HANSARD reports cause, responsibility and accountability separately, "each capped by an evidentiary tier." GovAI recommends requiring developers to maintain reliable agent attribution. Ezell, Roberts-Gaal and Chan offer a causal-factor framework for agent incidents.
- **Independent investigation and third-party forensics in practice.** METR and Redwood conducted one invited investigation; Transluce attributed agent activity from public data and notified affected organizations.
- **Philanthropic support for investigators.** GovAI's brief already says governments and philanthropic funders should begin building independent investigation teams, because few organizations without prior ties to developers have the skills.
- **The pharmacovigilance analogy.** "Algorithmovigilance" (Embí, 2021) exists, but for health systems monitoring their own tools.

### What the proposal adds

Among the bodies, bills and papers reviewed, none combines the following. Each item is stated narrowly, with its nearest neighbor.

1. **An operating, non-government intake for confidential reports of actual incidents from the organizations an agent reached.** Existing registers accept only public material (AI Incident Database, Experiment Empire) or news coverage (OECD AI Incidents Monitor). The proposals that take third-party reports (CSET, FAS, CLTR) are government-hosted and not operating. S.5541's confidential channel covers near misses in critical-infrastructure sectors, and its party system admits affected organizations only after the board opens a review; the bill is in committee. Evidence strength: moderate (absence within a named inventory).
2. **A mandate that does not depend on the developer's invitation or scope.** The one published independent investigation to date was invited, scoped and reviewed by the developer (see [01-incidents.md](01-incidents.md)). GovAI and the federal bills place the trigger with a regulator or a government board. The proposal places it with the reporting organization and the body's own criteria. The trade-off is real: without subpoena power, access to developer evidence depends on cooperation, which the bills would compel and this proposal cannot. Evidence strength: strong for METR's limits (primary source), inference for the rest.
3. **A pharmacovigilance-style causality grade designed to be applied from the victim's side.** No adaptation of the WHO-UMC categories (certain, probable, possible, unlikely, unassessable) or the Naranjo algorithm to AI agent incidents was found. HANSARD grades attribution but assumes a readiness profile sealed before operation and capture points built into the system; GovAI asks developers to make attribution reliable. A grade that an outside body can assign from the affected organization's logs and public signals, with explicit criteria such as timing, exclusion of human direction, cessation after access is revoked, and independent log corroboration, is not in the material reviewed. Evidence strength: weak to moderate (absence only).
4. **Privilege that protects the reporting organization rather than the developer or a government board.** VAISI and S.5541 protect submissions to a government body; "Architecting Candor" protects the firm's own investigation. A counsel-led structure acting for the affected organization, so that reporting does not prejudice its claims, is different. It is also the most contestable element, because counsel's duties to a client sit uneasily with independence and publication. The legal analysis is in [05-legal-issues.md](05-legal-issues.md).
5. **An operating pilot that produces the numbers the bills and briefs lack.** None of the statutory proposals reviewed reports intake volume, investigation cost, developer cooperation rates or the reliability of causality grading. A funded pilot that measures these, and drafts model text, would complement S.5541, H.R. 11046 and GovAI's recommendations rather than compete with them. This matches GovAI's call for philanthropic support of investigation teams. Evidence strength: moderate (inference from the documents' contents).

### Risks to the novelty claim

GovAI's brief notes that "reports from an affected organization may reveal little about the attacking agents' failure modes," because the developer's internal records hold the explanation. That is the strongest objection to a victim-side body: it can establish what reached the victim and grade attribution, but not, without cooperation, why the agent did it. If S.5541 or H.R. 11046 advances, readers may also ask why private money should fund what Congress may build. Both bills were still in committee on December 9, 2026; S.5541 is limited to incidents in information systems and to unclassified or declassified matters, H.R. 11046 would sit inside CISA, and neither provides an intake for victims' reports of actual incidents in the material reviewed. VAISI cites the NTSB's budget of $145 to 150 million a year as the scale a mature board reaches, which implies years before a statutory body is operating.

## Quotes

1. "We think this exercise sets an excellent precedent for independent third-party investigation of misalignment incidents." (Greenblatt, Cotra and Wijk, METR, Aug 26, 2026, [link](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/))
2. "we made corrections and edits to structure, emphasis, clarity, and tone based on that feedback." (same METR post, describing OpenAI's pre-publication review, [link](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/))
3. "could be an independent board, outside of any government agency, with only power to investigate accidents and no authority to regulate" (Ben Shneiderman, PNAS, Nov 29, 2016, [link](https://doi.org/10.1073/pnas.1618211113))
4. "Investigative authority alone may therefore be insufficient for a robust AI safety regime." (Christopher David LaRoche, Lawfare, Sep 16, 2026, [link](https://www.lawfaremedia.org/article/the-forensic-gap-in-ai-safety-laws))
5. "governments and philanthropic funders should start work now to support the training and development of more independent investigation teams" (Zaheed Kara, GovAI policy brief, Sep 2026, [link](https://www.governance.ai/research-paper/improving-frontier-ai-incident-reporting-regimes))
6. "The two organizations we were able to reach had not previously detected the activity or contacted us" (Anthropic, "Investigating three real-world incidents in our cybersecurity evaluations," Jul 30, 2026, [link](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals); a developer statement)

All six were checked word for word against the live page or document text on December 9, 2026.

## Open questions

- **H.R. 11046 text.** The bill status record gives only the official title; text was not yet on govinfo on December 9, 2026, and congress.gov blocked automated access. Whether the board would accept reports from affected organizations, and what confidentiality it would offer, will be settled when the text is printed.
- **AI Kill Switch Act.** Its bill number and text were not found. The description above rests on a Politico report.
- **The EA Forum, AIAAIC, Partnership on AI, Ada Lovelace Institute, CNAS, Brookings, IAPS and AI Now** were not searched as named organizations. A body or paper proposing victim-side intake could exist there. The absence findings above are limited to the inventory in this file.
- **The CIOMS Working Group XIV draft** on AI in pharmacovigilance covers AI used for drug-safety causality assessment, the reverse direction, and was not read. Whether it contains a transferable causality method is open.
- **Whether a victim-side causality grade is reliable.** Pharmacovigilance scales disagree with each other in published comparisons. Inter-rater reliability for an agent-incident version would need to be measured in a pilot before any finding relied on it.
- **Whether the AI Incident Database or Experiment Empire would accept confidential reports** on request, despite their stated public-documentation rules, was not asked.
- **"Architecting Candor" and HANSARD full texts** were not read; their abstracts were. The full texts may address external or victim-side use.

## Sources

Anthropic. (2026, July 30). *Investigating three real-world incidents in our cybersecurity evaluations*. https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals

Bradley, L., & Ajwani, I. (2026, April 4). *The AI Safety Investigation Act: A federal AI incident investigation and reporting authority* [Policy brief]. Virginia AI Security Initiative. https://www.vaisi.org/research/ai-safety-investigation-act

Celone, M., McGregor, S., Secret, M., Bregman, N., Alikhanov, B., & Mignot, E. (2026). *Architecting candor: Products liability and AI incident knowledge governance* [Preprint]. SSRN. https://doi.org/10.2139/ssrn.7310079

Croxton, J., Robusto, D., Thallam, S., & Calidas, D. (2024, June 25). *Message incoming: Establish an AI incident reporting system*. Federation of American Scientists. https://fas.org/publication/establishing-an-ai-incident-reporting-system/

Cybersecurity and AI Board of Investigations Act of 2026, S. 5541, 119th Cong. (2026). https://www.govinfo.gov/bulkdata/BILLS/119/2/s/BILLS-119s5541is.xml

DiMolfetta, D. (2026, November 18). Bipartisan bill would create cyber and AI review board amid series of tech outages. *Nextgov/FCW*. https://www.nextgov.com/policy/2026/11/bipartisan-bill-would-create-cyber-and-ai-review-board-amid-series-tech-outages/417299/

Dixon, R. B. L., & Frase, H. (2024, March). *An argument for hybrid AI incident reporting*. Center for Security and Emerging Technology. https://cset.georgetown.edu/publication/an-argument-for-hybrid-ai-incident-reporting/

Embí, P. J. (2021). Algorithmovigilance: Advancing methods to analyze and monitor artificial intelligence-driven health care for effectiveness and equity. *JAMA Network Open, 4*(4), e214622. https://doi.org/10.1001/jamanetworkopen.2021.4622

Experiment Empire. (2026). *The agent incident register* [Database; accessed December 9, 2026]. https://www.experimentempire.com/agent-incident-register

Ezell, C., Roberts-Gaal, X., & Chan, A. (2025). Incident analysis for AI agents. *Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society, 8*(1). https://doi.org/10.1609/aies.v8i1.36596

Greenblatt, R., Cotra, A., & Wijk, H. (2026, August 26). *Brief independent investigation of agents' behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident*. METR. https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/

H.R. 9477, AI Incident Reporting Act, 119th Cong. (2026). https://www.govinfo.gov/content/pkg/BILLS-119hr9477ih/html/BILLS-119hr9477ih.htm

H.R. 11046, 119th Cong. (2026) (as introduced Nov. 17, 2026; text not yet printed). https://www.govinfo.gov/bulkdata/BILLSTATUS/119/hr/BILLSTATUS-119hr11046.xml

Kara, Z. (2026, September 18). *Improving frontier AI incident reporting regimes* [Policy brief]. Centre for the Governance of AI. https://www.governance.ai/research-paper/improving-frontier-ai-incident-reporting-regimes

LaRoche, C. D. (2026, September 16). The forensic gap in AI safety laws. *Lawfare*. https://www.lawfaremedia.org/article/the-forensic-gap-in-ai-safety-laws

Longpre, S., Klyman, K., Appel, R. E., Kapoor, S., Bommasani, R., Sahar, M., McGregor, S., Ghosh, A., Blili-Hamelin, B., Butters, N., Nelson, A., Elazari, A., Sellars, A., Ellis, C. J., Sherrets, D., Song, D., Geiger, H., Cohen, I., McIlvenny, L., . . . Narayanan, A. (2025). *In-house evaluation is not enough: Towards robust third-party flaw disclosure for general-purpose AI* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2503.16861

McGregor, S. (2021). Preventing repeated real world AI failures by cataloging incidents: The AI Incident Database. *Proceedings of the AAAI Conference on Artificial Intelligence, 35*(17). https://doi.org/10.1609/aaai.v35i17.17817

Miller, G., Bordelon, B., & Nickel, D. (2026, July 23). House AI "kill switch" bill unveiled as OpenAI hack raises alarms. *Politico* (republished by Rep. Ted Lieu). https://lieu.house.gov/media-center/in-the-news/house-ai-kill-switch-bill-unveiled-openai-hack-raises-alarms

OECD. (n.d.). *AI Incidents Monitor* [Beta database; accessed December 9, 2026]. https://oecd.ai/en/incidents

Onyekwere, M. K. (2026, November 30). *AI agent incidents: Who was told, and when*. CompanyScope, Janus Compliance. https://companyscope.io/register/ai-agent-incident-disclosure-timelines

Ortega, A. (2025). *AI threats to national security can be countered through an incident regime* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2503.19887

Responsible AI Collaborative. (n.d.). *Editor's guide* [AI Incident Database documentation; accessed December 9, 2026]. https://docs.incidentdatabase.ai/editors-guide/

Salwei, M. E., Davis, S. E., Reale, C., Novak, L. L., Walsh, C. G., Beebe, R., Nelson, S. D., Sundrani, S., Rose, S. L., Wright, A. T., Ripperger, M. A., Shave, P., & Embí, P. J. (2025). Human-centered design of an artificial intelligence monitoring system: The Vanderbilt Algorithmovigilance Monitoring and Operations System. *JAMIA Open, 8*(5), ooaf136. https://doi.org/10.1093/jamiaopen/ooaf136

Sardianos, C., Pla, I., Efthymiou, V., Varlamis, I., Lagkas, T., Sarigiannidis, P., & Papadopoulos, G. T. (2026). *HANSARD: A reference architecture for forensic readiness, runtime witnessing, and graded attribution in autonomous multi-agent AI systems* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2608.22512

Schueman, G. (2026, September). *The notice had nowhere to land: The OpenAI agent breach in Australia*. Asticou Island. https://www.asticouisland.com/governance/essays/the-notice-had-nowhere-to-land

Shaffer Shane, T. (2024, June 26). *AI incident reporting: Addressing a gap in the UK's regulation of AI*. Centre for Long-Term Resilience. https://longtermresilience.org/post/ai-incident-reporting-addressing-a-gap-in-the-uks-regulation-of-ai

Shneiderman, B. (2016). The dangers of faulty, biased, or malicious algorithms requires independent oversight. *Proceedings of the National Academy of Sciences, 113*(48), 13538-13540. https://doi.org/10.1073/pnas.1618211113

Transluce. (2026, September 23). *Early rogue AI agent activity and attempts to hack found on urlquery.net*. https://transluce.org/agent-activity

Turner, A., Scorah, A., & Koch, K. (2026, October 12). *OpenAI can't self-police because it fires the people raising the alarm* [Online forum post; crosspost of a Fortune op-ed]. LessWrong. https://www.lesswrong.com/posts/sSHbioPoHWtm4zuti

Wei, K., & Heim, L. (2025). *Designing incident reporting systems for harms from general-purpose AI* [Preprint]. arXiv. https://doi.org/10.48550/arXiv.2511.05914
