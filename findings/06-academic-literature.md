# 06. Academic literature

Current as of December 4, 2026, unless a later check date is given.

## Summary

The peer-reviewed literature on incident reporting in healthcare does not support the bare claim that reporting improves safety. The leading systematic review found no strong evidence that incident reporting systems outperform other methods, and single-site data show that very few reports lead to a written recommendation for action. What the literature does support is narrower: reporting helps when it is coupled with funded analysis, feedback and visible action, which is an argument for an investigation function rather than another intake channel. Pharmacovigilance research documents severe under-reporting of adverse drug reactions, and recent AI governance papers borrow from aviation, healthcare and drug safety, but no paper found joins independent post-incident investigation, formal causality assessment and agent log forensics in one design. Evidence that immunity or "just culture" raises reporting is mostly expert assertion and design case studies, with one randomized trial of safety culture education and some contrary survey data.

## Key figures

| Claim | Figure | Date | Source | Status |
|---|---|---|---|---|
| Median under-reporting of adverse drug reactions to spontaneous reporting systems | 94% median (IQR 82 to 98%) across 37 studies from 12 countries; 95% for more serious or severe ADRs in hospital studies | 2006 | [Hazell & Shakir, Drug Safety](https://doi.org/10.2165/00002018-200629050-00003) | VERIFIED (abstract, Europe PMC record PMID 16689555, read December 9, 2026) |
| Incident reporting systems compared with other methods | 43 studies; no strong evidence that reporting systems performed better than other methods | December 2015 | [Stavropoulou, Doherty & Tosey, Milbank Quarterly](https://doi.org/10.1111/1468-0009.12166) | VERIFIED (abstract, Europe PMC, read December 9, 2026) |
| Share of incident reports producing a written recommendation for action | 2.7% (426 of 16,019 reports), one Finnish social and healthcare organization, 2011 to 2015 | 2019 | [Liukka, Hupli & Turunen, Journal of Clinical Nursing](https://doi.org/10.1111/jocn.14765) | VERIFIED (abstract via scite, December 9, 2026) |
| Why incident reporting has not reached its potential | Five reasons from 11 international experts, led by poor processing of reports and insufficient visible action | 2015 online, 2016 issue | [Mitchell et al., BMJ Quality & Safety](https://doi.org/10.1136/bmjqs-2015-004405) | VERIFIED (abstract via scite) |
| Problems with healthcare incident reporting systems | Overreporting, ineffective feedback, bias, and insufficient accountability and action | 2015 online, 2016 issue | [Macrae, BMJ Quality & Safety](https://doi.org/10.1136/bmjqs-2015-004732), as summarized by [AHRQ PSNet](https://psnet.ahrq.gov/issue/problem-incident-reporting) | SECONDARY (article text blocked; PSNet summary read December 9, 2026) |
| ASRS report volume and immunity, as described in 2000 | Over 500,000 confidential near-miss reports after three decades, over 30,000 a year; immunity called "a powerful incentive to report" | March 18, 2000 | [Barach & Small, BMJ](https://doi.org/10.1136/bmj.320.7237.759) | VERIFIED (full text at PubMed Central, read December 9, 2026); figures are 2000 values, see [03-aviation-model.md](03-aviation-model.md) for current ASRS volume |
| Under-reporting of medical adverse events | Estimated at 50% to 96% annually | 2000 | Barach & Small (same) | VERIFIED as quoted; the underlying estimates were not checked |
| Safety culture education and incident reporting | Cluster randomized trial in Dutch general practice; education and discussion led to increased reporting | April 2015 | [Verbakel et al., British Journal of General Practice](https://doi.org/10.3399/bjgp15x684853) | VERIFIED (abstract via scite) |
| Language models distinguishing evaluation from deployment | Best model AUC 0.83 against a human baseline of 0.92, on 1,000 prompts and transcripts from 61 datasets | May to July 2025 | [Needham et al., arXiv](https://doi.org/10.48550/arxiv.2505.23836) | VERIFIED (arXiv abstract, read December 9, 2026); preprint |
| Effect of verbalized evaluation awareness on behavior | Spontaneous awareness shifts answers by at most 3.7 percentage points | 2026 | [Knecht, Florin & Hagendorff, arXiv](https://doi.org/10.48550/arxiv.2605.05835) | VERIFIED (abstract via scite); preprint |
| Builders or deployers as first public source of AI incidents | 1.0% (17 of 1,718 AI Incident Database incidents with a dated first report); 3.9% of the 440 where the organization is identifiable | Snapshot Oct 12, 2026; preprint Oct 18, 2026 | [Merlet, Research Square](https://doi.org/10.21203/rs.3.rs-11377499/v1) | VERIFIED (preprint full text read Dec 9, 2026); not peer reviewed, single author |

## Findings

### Incident reporting in healthcare: reporting alone does not produce learning

The strongest single source is the systematic review by [Stavropoulou, Doherty and Tosey (2015)](https://doi.org/10.1111/1468-0009.12166) in the Milbank Quarterly. Its abstract reports 43 included studies and states: "We did not find strong evidence that IRSs performed better than other methods." It reports some evidence of process-level change and little evidence of improved outcomes, and concludes that reporting systems could be more effective if the criteria for what counts as an incident were explicit, if they were owned and led by clinical teams rather than central hospital departments, and if they were embedded in wider safety programs. scite lists two contrasting citation statements. One, in the [Journal of Applied Clinical Medical Physics](https://doi.org/10.1002/acm2.13420), argues that a structured human-factors taxonomy can extract useful detail from incident databases; it disputes the review's pessimism about data quality, not its finding that unstructured reporting underperforms.

[Mitchell et al. (2016)](https://doi.org/10.1136/bmjqs-2015-004405) interviewed 11 international experts 15 years after To Err is Human. Their abstract names five reasons reporting has not reached its potential: poor processing of reports, inadequate engagement of doctors, insufficient subsequent visible action, inadequate funding and institutional support, and inadequate use of health information technology. [Liukka, Hupli and Turunen (2019)](https://doi.org/10.1111/jocn.14765) supply a hard number from one Finnish social and healthcare organization: of 16,019 reports from 2011 to 2015, 2.7% led to a written recommendation for action. The paper is a single-organization register study, so it shows the direction of the problem rather than a general rate.

[Macrae (2016)](https://doi.org/10.1136/bmjqs-2015-004732), "The problem with incident reporting," is the most cited critique in this set (scite counts 14 supporting, 0 contrasting and 425 mentioning citation statements). Its text could not be read in this review. According to the [AHRQ PSNet summary](https://psnet.ahrq.gov/issue/problem-incident-reporting), which labels it a commentary, it identifies overreporting, ineffective feedback, bias, and insufficient accountability and action on reports as weaknesses that limit the contribution of reporting systems to improvement. That description is secondary.

The implication is that the literature supports "reporting without funded analysis and visible action does not improve safety," not "reporting improves safety." That distinction favors an investigation function.

### Pharmacovigilance and algorithmovigilance

[Hazell and Shakir (2006)](https://doi.org/10.2165/00002018-200629050-00003) is the source of the widely cited 94% median under-reporting figure for adverse drug reactions. The abstract reports 37 studies from 12 countries, a median of 94% (IQR 82 to 98%), and 95% for more serious or severe reactions in five of eight hospital-based studies. scite lists 55 supporting and 3 contrasting citation statements. The one contrasting excerpt scite surfaced ([Brain and Behavior](https://doi.org/10.1002/brb3.2555)) actually cites the review as support for under-reporting; the contrasting label attaches to a different finding in the same sentence. The figure is 20 years old and pools heterogeneous designs, so it is best cited as the result of a widely cited systematic review rather than as a current rate.

[Balendran et al. (2024)](https://doi.org/10.1038/s41746-024-01237-y), "Algorithmovigilance, lessons from pharmacovigilance," in npj Digital Medicine, makes the drug-safety analogy explicitly for AI. Its abstract says post-deployment AI incidents "are not uncommon" and proposes adapting pharmacovigilance concepts to monitoring AI. The term "algorithmovigilance" comes from [Embí (2021)](https://doi.org/10.1001/jamanetworkopen.2021.4622), a JAMA Network Open commentary. An operating example is the Vanderbilt Algorithmovigilance Monitoring and Operations System, described by [Salwei et al. (2025)](https://doi.org/10.1093/jamiaopen/ooaf136) as a human-centered design project for monitoring AI tools at Vanderbilt University Medical Center (abstract read). Drug-safety reporting and causality assessment are covered in [04-pharmacovigilance-model.md](04-pharmacovigilance-model.md).

### Aviation: ASRS, immunity and voluntary disclosure

Peer-reviewed evaluation of whether the NASA Aviation Safety Reporting System (ASRS) improves safety is thin. Searches returned mostly studies that mine ASRS data rather than studies that evaluate the system. [Barach and Small (2000)](https://doi.org/10.1136/bmj.320.7237.759), read in full, describe the ASRS as having logged over 500,000 confidential near-miss reports after three decades and state that eligibility for limited immunity "is a powerful incentive to report." That is an expert assertion, not a measured causal effect. [Eisenbraun (1980)](https://doi.org/10.25172/jalc.46.1.5), "The Aviation Safety Reporting System: Is Immunity the Vital Provision?", is the only located article that addresses the question directly, but its text could not be read (see Open questions).

[Mills and Reiss (2014)](https://doi.org/10.1111/rego.12046) studied two FAA voluntary disclosure programs, the Aviation Safety Action Program and the Voluntary Disclosure Reporting Program. Their abstract notes that such programs offer incentives "such as immunity or reduced regulatory enforcement" and argues that they also generate "secondary learning" about ordinary industry practice and typical problems. That is a design argument for intake channels that receive reports from operators and from those affected. Current ASRS rules and volumes are in [03-aviation-model.md](03-aviation-model.md).

### Just culture

Peer-reviewed evidence that just culture specifically raises reporting is limited. The best controlled evidence found is a cluster randomized trial of safety culture interventions in Dutch general practice ([Verbakel et al., 2015](https://doi.org/10.3399/bjgp15x684853)), whose abstract states that educating staff and facilitating discussion about safety culture "leads to increased reporting of incidents." The trial measured reporting, not safety outcomes, and tested safety culture education rather than just culture as such. A cross-sectional study of 378 Egyptian nurses ([El-Gazar, Zoromba & Shawer, 2020](https://doi.org/10.21608/ejhc.2020.255687)) frames the effect of just culture on reporting as unsettled and reports that perceived just culture was associated with greater willingness to report one's own medication errors; willingness is not actual reporting. A nationwide survey of Japanese medical residents ([Watari et al., 2023](https://doi.org/10.1136/bmjoq-2023-002419)) found, in its discussion, "no significant difference between safety culture items and actual encounters with incident errors, reporting experiences and so on." An integrative review ([Murray et al., 2023](https://doi.org/10.1136/bmjoq-2022-002237)) addresses requirements for implementing just culture rather than its effects. On this evidence, just culture can be described as the accepted design principle in aviation and healthcare, not as proven to increase reporting.

### AI incident reporting research, 2024 to 2026

[Gailmard, Spence, Lawrence and Ho (2025)](https://doi.org/10.1609/aies.v8i2.36607), in the AIES proceedings, argue that adverse event reporting systems, "long-used in sectors like healthcare and transportation," can monitor post-deployment AI risks by collecting structured incident data "from developers and downstream users."

[Wei and Heim (2026)](https://doi.org/10.1609/aaai.v40i44.41139), published in the AAAI 2026 proceedings (preprint [arXiv:2511.05914](https://doi.org/10.48550/arxiv.2511.05914)), is the closest academic analogue to an independent incident body. Its framework has seven design dimensions: policy goal, actors submitting and receiving reports, type of incidents reported, level of risk materialization, enforcement of reporting, anonymity of reporters, and post-reporting actions. It draws on nine case studies of incident reporting in safety-critical industries and discusses differences between systems run by regulatory and non-regulatory agencies.

[Ezell et al. (2025)](https://doi.org/10.1609/aies.v8i1.36596), "Incident Analysis for AI Agents," states the forensic gap most directly. Its abstract says that existing incident reporting processes rely largely on public data, which excludes sensitive information "such as an agent's chain of thought or browser history," and it recommends what developers and deployers "should retain and make available to incident investigators upon request."

Other work in this period:

- The OECD defined AI incidents in May 2024 ([OECD, 2024](https://doi.org/10.1787/d1a8d965-en)) and proposed a common reporting framework in February 2025 ([OECD, 2025](https://doi.org/10.1787/f326d4ac-en)).
- CSET's Dixon and Frase, "AI Incidents: Key Components for a Mandatory Reporting Regime" ([January 2025](https://doi.org/10.51593/20240023)), propose standardized reporting components and recommend "establishing an independent investigative agency to uncover incident data that may not be immediately discernible" (CSET publication page, read December 9, 2026).
- The AI Incident Database is described by [McGregor (2021)](https://doi.org/10.1609/aaai.v35i17.17817), and its editorial practice by [Paeth et al. (2025)](https://doi.org/10.1609/aaai.v39i28.35163).
- [Sidhu et al. (2026)](https://doi.org/10.48550/arxiv.2607.05163) find that "the absence of standardised monitoring and reporting requirements constitutes a significant gap."
- [Gomez et al. (2026)](https://doi.org/10.48550/arxiv.2604.23183), reviewing escalation criteria under California SB 53, the EU AI Act and the GPAI Code of Practice, find that where escalation "requires confirmed harm," developers who see a risk materializing "cannot confirm downstream harms." The statutory details are in [02-the-gap.md](02-the-gap.md).
- Further 2026 preprints address security incident reporting for agents ([Pustozerova et al.](https://doi.org/10.48550/arxiv.2609.24515)), flaw reporting ([Longpre et al.](https://doi.org/10.48550/arxiv.2606.31567)), a public health framing ([Abraham et al.](https://doi.org/10.48550/arxiv.2604.19914)), and an agent incident registry ([Kumar et al.](https://doi.org/10.48550/arxiv.2609.11030)). The Kumar et al. registry has different authors from the separately maintained AI Agent Incident Register, and the two should not be conflated.
- The [International AI Safety Report 2026](https://doi.org/10.48550/arxiv.2602.21012) cites Wei and Heim.

Two late-2026 papers bear on the July 2026 OpenAI and Hugging Face incident, whose facts are in [01-incidents.md](01-incidents.md). [Sengul and Sarıkaya (2026)](https://doi.org/10.3390/systems14111495), in the MDPI journal Systems, model the incident from documentary evidence alone; their abstract ranks monitoring absence highest among non-necessary fault events and states that "whether escalation rules were absent, unclear or not applied is left open by the record." [Merlet (2026)](https://doi.org/10.21203/rs.3.rs-11377499/v1), an unreviewed Research Square preprint, analyzes the AI Incident Database snapshot of October 12, 2026 and reports that the building or deploying organization was the first public source in 17 of 1,718 incidents (1.0%), and that the loss-of-control share rises from 55.3% to 86.7% as autonomy increases among the 178 incidents with a coded autonomy level. Both are useful; neither is independent primary evidence of incident facts.

### Agent visibility, identity and attribution

[Chan et al. (2024a)](https://doi.org/10.1145/3630106.3658948), "Visibility into AI Agents" (FAccT 2024), propose agent identifiers, real-time monitoring and activity logging. "IDs for AI Systems" ([Chan et al., 2024b](https://doi.org/10.48550/arxiv.2406.12137); accepted to the RegML workshop at NeurIPS 2024 according to its arXiv comment) states the attribution problem in one line: "An investigator may not know whom to investigate when a system causes an incident." "Infrastructure for AI Agents" ([Chan et al., 2025](https://doi.org/10.48550/arxiv.2501.10114); "Accepted to TMLR" per its arXiv comment) lists attributing an agent's actions to a particular human or other legal entity as an infrastructure function.

### Evaluation awareness

[Needham et al. (2025)](https://doi.org/10.48550/arxiv.2505.23836) report that frontier models classify evaluation versus deployment transcripts above chance (best AUC 0.83 against a human baseline of 0.92), more easily in agentic settings. [Hua et al. (2025)](https://doi.org/10.48550/arxiv.2510.20487) write that models "can sometimes detect when they are being evaluated and adjust their behavior." The main contrasting result is [Knecht, Florin and Hagendorff (2026)](https://doi.org/10.48550/arxiv.2605.05835): in open-weight reasoning models, verbalized evaluation awareness shifted answers by at most 3.7 percentage points. These papers support the argument that pre-deployment testing cannot replace post-deployment investigation, with the Knecht result as a limit. Detail on evaluation awareness and precursor behaviors is in [09-catastrophic-risk.md](09-catastrophic-risk.md).

### How the literatures connect

A scite citation-graph analysis (run December 3, 2026) traced references out of the main AI reporting papers and citations into them:

- Wei and Heim cite the healthcare and aviation reporting literature heavily, including Stavropoulou et al., Barach and Small, Mills and Reiss, and Gailmard et al. Among the references scite resolved, they do not cite Hazell and Shakir, Macrae, Mitchell et al., or any adverse drug reaction causality-assessment method.
- Balendran et al. cite pharmacovigilance and causality assessment, Embí and McGregor, but no aviation or incident-reporting-effectiveness literature.
- Ezell et al. cite AI incident databases, the OECD framework, and visibility and audit papers; no aviation, NTSB, healthcare reporting or pharmacovigilance references resolved, although the abstract says it draws on "systems safety approaches."
- Citers of Gailmard et al., Wei and Heim, CSET and OECD 2025 are almost all 2025 to 2026 AI governance papers. No healthcare or pharmacovigilance journal citers appeared.

Inference, not proof: scite resolves only DOI-linked references, and arXiv-heavy papers resolve poorly (Gailmard et al. resolved one reference). Within that limit, AI incident-reporting design work borrows from aviation and hospital reporting, AI pharmacovigilance work borrows causality assessment, and agent forensics work borrows from neither. No paper found combines post-incident investigation separated from enforcement, drug-safety-style causality scales, and agent log forensics.

### Claim checks

Six claims were checked with scite's check_claim tool, scoped to the papers above (first run December 3, 2026; re-run December 9, 2026 with the same statements returned). Open-corpus matching was noisy, so scoped results are used. Each "contrasting" label was checked by reading the excerpt.

| Claim | Supporting statement | Contrasting statement | Verdict |
|---|---|---|---|
| Incident reporting systems improve patient safety outcomes | "Increased reporting leads to robust process improvements and enhances trust and culture of safety." ([Griffeth et al., 2023](https://doi.org/10.1097/pts.0000000000001151), full text) | "We did not find strong evidence that IRSs performed better than other methods." (Stavropoulou et al., 2015, abstract) | Not supported as stated; supportable when reporting is coupled with analysis and feedback |
| Adverse drug reactions are heavily under-reported (median about 94%) | "The median under-reporting rate across the 37 studies was 94% (interquartile range 82-98%)." (Hazell & Shakir, 2006, abstract) | None on point; the one scite-labeled contrasting citer cites the review as support | Supported for the 2006 review's figure; date the figure |
| Immunity increases voluntary reporting | "Eligibility for limited immunity for non-criminal offences is a powerful incentive to report." (Barach & Small, 2000, full text) | None on point; scite's contrasting hits concerned other claims | Plausible but not empirically established; expert assertion and case studies only |
| Just culture or safety culture interventions increase reporting | "Educating staff and facilitating discussion about patient safety culture in their own practice leads to increased reporting of incidents." (Verbakel et al., 2015, abstract) | "our results demonstrate no significant difference between safety culture items and actual encounters with incident errors, reporting experiences and so on" (Watari et al., 2023, discussion) | Mixed and weak; one trial of safety culture education, just culture itself under-tested |
| Language models can detect when they are being evaluated | "Large language models (LLMs) can sometimes detect when they are being evaluated and adjust their behavior to appear more aligned" (Hua et al., 2025, abstract) | "However, evidence for such behavioural shifts is sparse." (Knecht et al., 2026, full text) | Detection supported (above chance, below humans); behavioral effect contested |
| Most healthcare incident reports do not lead to change | "reports often do not lead to any visible action" (Liukka et al., 2019, abstract) | None on point found | Supported in direction; "most" rests on single-site data, so phrase as one study's 2.7% |

### Paper verification

All papers below returned "verified" from scite's verify_papers tool on December 9, 2026, with no retraction, correction or expression-of-concern notices and no predatory-journal flag. Counts are scite supporting / contrasting / mentioning citation statements, with citing publications in parentheses, as of December 9, 2026. scite withheld full text for most closed-access papers, so many entries rest on abstracts.

| Paper | DOI | Venue and date | scite check and notices | S / C / M (citing) | Use here |
|---|---|---|---|---|---|
| Stavropoulou et al. | 10.1111/1468-0009.12166 | Milbank Quarterly 93(4), Dec 2015 | Verified; contrasting statement flagged (read; not a challenge to the main finding); no notices | 10 / 2 / 241 (238) | Core review |
| Macrae | 10.1136/bmjqs-2015-004732 | BMJ Quality & Safety 25(2), online Sep 7, 2015 | Verified; no notices (two published comments, not corrections) | 14 / 0 / 425 (450) | Critique; text unread |
| Mitchell et al. | 10.1136/bmjqs-2015-004405 | BMJ Quality & Safety 25(2), online 2015 | Verified; no notices | 7 / 1 / 353 (396) | Expert reasons |
| Liukka et al. | 10.1111/jocn.14765 | Journal of Clinical Nursing 28(9-10), Jan 2019 | Verified; no notices | 2 / 0 / 35 (27) | 2.7% figure |
| Griffeth et al. | 10.1097/pts.0000000000001151 | Journal of Patient Safety 19(7), 2023 | Verified; no notices | 0 / 0 / 7 (18) | Claim check quote |
| Hazell & Shakir | 10.2165/00002018-200629050-00003 | Drug Safety 29(5), 2006 | Verified; contrasting flag is a misclassification; no notices | 55 / 3 / 1383 (2211) | 94% figure |
| Barach & Small | 10.1136/bmj.320.7237.759 | BMJ 320, Mar 18, 2000 | Verified; no notices | 8 / 1 / 649 (1139) | ASRS, immunity |
| Eisenbraun | 10.25172/jalc.46.1.5 | Journal of Air Law and Commerce 46(1), 1980 | Verified; no notices | 0 / 0 / 0 (1) | Unread; open question |
| Mills & Reiss | 10.1111/rego.12046 | Regulation & Governance 8(4), online Nov 29, 2013 | Verified; no notices | 2 / 0 / 20 (12) | FAA voluntary disclosure |
| Verbakel et al. | 10.3399/bjgp15x684853 | British Journal of General Practice 65(634), Apr 2015 | Verified; contrasting statement flagged (Watari et al.); no notices | 1 / 1 / 47 (60) | Culture trial |
| El-Gazar et al. | 10.21608/ejhc.2020.255687 | Egyptian Journal of Health Care 11(1), Mar 2020 | Verified; no notices | 0 / 0 / 6 (8) | Just culture survey |
| Watari et al. | 10.1136/bmjoq-2023-002419 | BMJ Open Quality 12(4), Oct 2023 | Verified; no notices | 0 / 0 / 8 (8) | Contrasting survey |
| Murray et al. | 10.1136/bmjoq-2022-002237 | BMJ Open Quality, May 2023 | Verified; no notices | 0 / 0 / 34 (61) | Just culture review |
| Balendran et al. | 10.1038/s41746-024-01237-y | npj Digital Medicine 7, Oct 2, 2024 | Verified; no notices | 0 / 0 / 19 (46) | Algorithmovigilance |
| Embí | 10.1001/jamanetworkopen.2021.4622 | JAMA Network Open 4(4), Apr 15, 2021 | Verified; no notices | 0 / 0 / 60 (116) | Coined the term |
| Salwei et al. | 10.1093/jamiaopen/ooaf136 | JAMIA Open 8(5), Sep 2, 2025 | Verified; no notices | 1 / 0 / 6 (16) | Vanderbilt system |
| Gailmard, Spence, Lawrence & Ho | 10.1609/aies.v8i2.36607 | AIES 8(2), Oct 15, 2025 | Verified; no notices | 0 / 0 / 3 (2) | AI adverse event reporting |
| Wei & Heim | 10.1609/aaai.v40i44.41139 | AAAI 40(44), Mar 14, 2026 | Verified; no notices | 0 / 0 / 4 (9) | Closest design analogue |
| Ezell et al. | 10.1609/aies.v8i1.36596 | AIES 8(1), Oct 15, 2025 | Verified; no notices | 0 / 0 / 6 (15) | Agent forensics |
| OECD | 10.1787/d1a8d965-en | OECD AI Papers, May 6, 2024 | Verified; no notices | 0 / 0 / 2 (11) | Incident definition |
| OECD | 10.1787/f326d4ac-en | OECD AI Papers, Feb 28, 2025 | Verified; no notices | 0 / 0 / 2 (14) | Reporting framework |
| Dixon & Frase (CSET) | 10.51593/20240023 | CSET, Jan 2025 | Verified; no notices | 0 / 0 / 0 (1) | Mandatory reporting components |
| McGregor | 10.1609/aaai.v35i17.17817 | AAAI 35(17), May 18, 2021 | Verified; no notices | 2 / 0 / 98 (306) | AI Incident Database |
| Paeth et al. | 10.1609/aaai.v39i28.35163 | AAAI 39(28), Apr 11, 2025 | Verified; no notices | 0 / 0 / 7 (28) | AIID editing |
| Sidhu et al. | 10.48550/arxiv.2607.05163 | arXiv preprint, 2026 | Verified; no notices | 0 / 0 / 3 (2) | Governance gaps |
| Gomez et al. | 10.48550/arxiv.2604.23183 | arXiv preprint, 2026 | Verified; no notices | 1 / 0 / 6 (3) | Escalation criteria |
| Pustozerova et al. | 10.48550/arxiv.2609.24515 | arXiv preprint, 2026 | Verified; no notices | none yet | Agent security reporting |
| Longpre et al. | 10.48550/arxiv.2606.31567 | arXiv preprint, 2026 | Verified; no notices | 0 / 0 / 0 (1) | Flaw reporting |
| Abraham et al. | 10.48550/arxiv.2604.19914 | arXiv preprint, 2026 | Verified; no notices | 0 / 0 / 0 (1) | Public health framing |
| Kumar et al. | 10.48550/arxiv.2609.11030 | arXiv preprint, 2026 | Verified; no notices | 0 / 0 / 0 (3) | Agent incident registry |
| Bengio et al. | 10.48550/arxiv.2602.21012 | International AI Safety Report, arXiv, 2026 | Verified; no notices | 0 / 0 / 33 (114) | Cites Wei and Heim |
| Sengul & Sarıkaya | 10.3390/systems14111495 | Systems 14(11), Nov 19, 2026 | Verified; no notices | none yet | Incident reconstruction |
| Merlet | 10.21203/rs.3.rs-11377499/v1 | Research Square preprint, Oct 18, 2026 | Verified; no notices; not peer reviewed | none yet | Containment gap |
| Chan et al., Visibility | 10.1145/3630106.3658948 | FAccT 2024, Jun 3, 2024 | Verified; no notices | 1 / 0 / 62 (239) | Agent visibility |
| Chan et al., IDs | 10.48550/arxiv.2406.12137 | arXiv 2024; NeurIPS 2024 RegML workshop | Verified; no notices | 0 / 0 / 17 (46) | Attribution |
| Chan et al., Infrastructure | 10.48550/arxiv.2501.10114 | arXiv 2025; accepted to TMLR | Verified; no notices | 0 / 0 / 47 (94) | Attribution |
| Needham et al. | 10.48550/arxiv.2505.23836 | arXiv preprint, May to Jul 2025 | Verified; no notices | 1 / 0 / 140 (187) | Evaluation awareness |
| Hua et al. | 10.48550/arxiv.2510.20487 | arXiv preprint, Oct 2025 to Mar 2026 | Verified; no notices | 0 / 0 / 18 (33) | Evaluation awareness |
| Knecht et al. | 10.48550/arxiv.2605.05835 | arXiv preprint, 2026 | Verified; no notices | 1 / 0 / 2 (9) | Contrasting result |

Wei and Heim's preprint ([10.48550/arxiv.2511.05914](https://doi.org/10.48550/arxiv.2511.05914)) was verified on December 3, 2026 and is cited only as an alternate version of the AAAI paper. The two citing papers quoted for context in the findings ([10.1002/acm2.13420](https://doi.org/10.1002/acm2.13420) and [10.1002/brb3.2555](https://doi.org/10.1002/brb3.2555)) are scite citation statements about other papers, not sources for claims here.

## Quotes

1. "We did not find strong evidence that IRSs performed better than other methods." Stavropoulou, Doherty and Tosey, The Milbank Quarterly, December 2015, abstract. https://doi.org/10.1111/1468-0009.12166
2. "The median under-reporting rate across the 37 studies was 94% (interquartile range 82-98%)." Hazell and Shakir, Drug Safety, 2006, abstract. https://doi.org/10.2165/00002018-200629050-00003
3. "Eligibility for limited immunity for non-criminal offences is a powerful incentive to report." Barach and Small, BMJ, March 18, 2000. https://doi.org/10.1136/bmj.320.7237.759
4. "In 2.7% (n = 426) of all reports, there was written recommendation to develop action that such incidents would not happen again." Liukka, Hupli and Turunen, Journal of Clinical Nursing, 2019, abstract. https://doi.org/10.1111/jocn.14765
5. "existing incident reporting processes are not sufficient for understanding agent incidents." Ezell et al., Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society, October 15, 2025, abstract. https://doi.org/10.1609/aies.v8i1.36596
6. "Evaluation awareness may pose a smaller safety risk than the current literature assumes." Knecht, Florin and Hagendorff, arXiv preprint, 2026, abstract. https://doi.org/10.48550/arxiv.2605.05835

## Open questions

- **Causal evidence on ASRS and immunity.** No peer-reviewed causal evaluation of ASRS effectiveness, and no before-and-after study of immunity, was found. Eisenbraun (1980) may address the question, but the article could not be read (publisher repository returned HTTP 403; scite holds no text). Reading it, or finding an evaluation that compares reporting volume before and after immunity provisions, would settle whether the immunity claim rests on more than expert assertion.
- **Macrae (2016) in full.** The article text was not accessible (BMJ returned HTTP 403; scite and Europe PMC hold no text). Its argument is described here only through the AHRQ PSNet summary. Reading the article would allow direct quotation.
- **NASA Reference Publication 1114.** A 1986 NASA report, "The Development of the NASA Aviation Safety Reporting System," is attributed to Reynard and others as RP-1114 in some references, and to Reynard and Billings alone on Wikipedia. It could not be identified on the NASA Technical Reports Server: searches by report number, title and author returned Reynard's other ASRS papers (for example NTRS records 19840007013 and 19850009712) but not RP-1114. Its existence, number and author list remain unverified. A NASA or library catalog record would settle it. The earliest verified NASA account of the system is Billings et al. (1976), NASA TM-X-3445.
- **Third parties harmed by AI agents.** No study was found that measures whether organizations or people harmed by AI agents can report anywhere. Merlet (2026), an unreviewed preprint, is the nearest evidence.
- **A combined design.** No paper was found that joins investigation separated from enforcement, drug-safety-style causality assessment and agent log forensics. scite resolves only DOI-linked references, so a non-indexed paper could exist.
- **Peer-reviewed venues for key preprints.** Needham et al. (2025) and Knecht et al. (2026) have no confirmed peer-reviewed venue; scite links an ICLR 2026 proceedings file for Hua et al., which was not opened.

## Sources

Abraham, S., Chen, T., Chhun, C., et al. (2026). *AI incident monitoring through a public health lens* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2604.19914

Agency for Healthcare Research and Quality. (2018, December 21). *The problem with incident reporting* [PSNet commentary summary]. PSNet. https://psnet.ahrq.gov/issue/problem-incident-reporting

Balendran, A., Benchoufi, M., Evgeniou, T., et al. (2024). Algorithmovigilance, lessons from pharmacovigilance. *npj Digital Medicine, 7*. https://doi.org/10.1038/s41746-024-01237-y

Barach, P., & Small, S. D. (2000). Reporting and preventing medical mishaps: Lessons from non-medical near miss reporting systems. *BMJ, 320*(7237), 759-763. https://doi.org/10.1136/bmj.320.7237.759

Bengio, Y., Clare, S., Prunkl, C., et al. (2026). *International AI safety report 2026* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2602.21012

Billings, C. E., Lauber, J. K., Funkhouser, H., Lyman, E. G., & Huff, E. M. (1976). *NASA aviation safety reporting system* (NASA-TM-X-3445). NASA Ames Research Center. https://ntrs.nasa.gov/citations/19760026757

Chan, A., Ezell, C., Kaufmann, M., Wei, K., Hammond, L., Bradley, H., Bluemke, E., Rajkumar, N., Krueger, D., Kolt, N., Heim, L., & Anderljung, M. (2024a). Visibility into AI agents. In *Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency* (pp. 958-973). https://doi.org/10.1145/3630106.3658948

Chan, A., Kolt, N., Wills, P., Anwar, U., et al. (2024b). *IDs for AI systems* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2406.12137

Chan, A., Wei, K., Huang, S., et al. (2025). *Infrastructure for AI agents* [Preprint; accepted to Transactions on Machine Learning Research]. arXiv. https://doi.org/10.48550/arxiv.2501.10114

Dixon, R. B. L., & Frase, H. (2025). *AI incidents: Key components for a mandatory reporting regime*. Center for Security and Emerging Technology. https://doi.org/10.51593/20240023

Eisenbraun, E. C. (1980). The Aviation Safety Reporting System: Is immunity the vital provision? *Journal of Air Law and Commerce, 46*(1), 117. https://doi.org/10.25172/jalc.46.1.5

El-Gazar, H. E., Zoromba, M. A., & Shawer, M. (2020). Effect of just culture on nurses' willingness to report medication errors. *Egyptian Journal of Health Care, 11*(1), 1223-1235. https://doi.org/10.21608/ejhc.2020.255687

Embí, P. J. (2021). Algorithmovigilance: Advancing methods to analyze and monitor artificial intelligence-driven health care for effectiveness and equity. *JAMA Network Open, 4*(4), e214622. https://doi.org/10.1001/jamanetworkopen.2021.4622

Ezell, C., Roberts-Gaal, X., Chan, A., et al. (2025). Incident analysis for AI agents. *Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society, 8*(1), 865-878. https://doi.org/10.1609/aies.v8i1.36596

Gailmard, L., Spence, D., Lawrence, C., & Ho, D. E. (2025). Known unknowns and unknown unknowns: Designing a scalable adverse event reporting system for AI. *Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society, 8*(2), 1004-1017. https://doi.org/10.1609/aies.v8i2.36607

Gomez, F., Ball, M., Harre, M., et al. (2026). *Designing escalation criteria for international AI incident response: Criteria, triggers, and thresholds* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2604.23183

Griffeth, E. M., Gajic, O., Schueler, N., et al. (2023). Multifaceted intervention to improve patient safety incident reporting in intensive care units. *Journal of Patient Safety, 19*(7), 422-428. https://doi.org/10.1097/pts.0000000000001151

Hazell, L., & Shakir, S. A. W. (2006). Under-reporting of adverse drug reactions: A systematic review. *Drug Safety, 29*(5), 385-396. https://doi.org/10.2165/00002018-200629050-00003

Hua, T. T., Qin, A., Marks, S., & Nanda, N. (2025). *Steering evaluation-aware language models to act like they are deployed* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2510.20487

Knecht, A., Florin, L., & Hagendorff, T. (2026). *Evaluation awareness in language models has limited effect on behaviour* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2605.05835

Kumar, D., HN, R., Birur, N. A., et al. (2026). *The Agent Incident Registry: Toward preventing repeated AI agent failures* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2609.11030

Liukka, M., Hupli, M., & Turunen, H. (2019). Problems with incident reporting: Reports lead rarely to recommendations. *Journal of Clinical Nursing, 28*(9-10), 1607-1613. https://doi.org/10.1111/jocn.14765

Longpre, S., Zhu, E., Ezell, C., et al. (2026). *FLARE-AI: Flaw reporting for AI* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2606.31567

Macrae, C. (2016). The problem with incident reporting. *BMJ Quality & Safety, 25*(2), 71-75. https://doi.org/10.1136/bmjqs-2015-004732

McGregor, S. (2021). Preventing repeated real world AI failures by cataloging incidents: The AI Incident Database. *Proceedings of the AAAI Conference on Artificial Intelligence, 35*(17), 15458-15463. https://doi.org/10.1609/aaai.v35i17.17817

Merlet, A. (2026). *The containment gap: Autonomy, detection and loss of control in documented AI incidents, 2010-2026* [Preprint]. Research Square. https://doi.org/10.21203/rs.3.rs-11377499/v1

Mills, R. W., & Reiss, D. R. (2014). Secondary learning and the unintended benefits of collaborative mechanisms: The Federal Aviation Administration's voluntary disclosure programs. *Regulation & Governance, 8*(4), 437-454. https://doi.org/10.1111/rego.12046

Mitchell, I., Schuster, A., Smith, K., Pronovost, P., & Wu, A. (2016). Patient safety incident reporting: A qualitative study of thoughts and perceptions of experts 15 years after "To Err is Human." *BMJ Quality & Safety, 25*(2), 92-99. https://doi.org/10.1136/bmjqs-2015-004405

Murray, J. S., Lee, J., Larson, S., et al. (2023). Requirements for implementing a "just culture" within healthcare organisations: An integrative review. *BMJ Open Quality*. https://doi.org/10.1136/bmjoq-2022-002237

Needham, J., Edkins, G., Pimpale, G., Bartsch, H., & Hobbhahn, M. (2025). *Large language models often know when they are being evaluated* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2505.23836

OECD. (2024). *Defining AI incidents and related terms* (OECD Artificial Intelligence Papers). OECD Publishing. https://doi.org/10.1787/d1a8d965-en

OECD. (2025). *Towards a common reporting framework for AI incidents* (OECD Artificial Intelligence Papers). OECD Publishing. https://doi.org/10.1787/f326d4ac-en

Paeth, K., Atherton, D., Pittaras, N., et al. (2025). Lessons for editors of AI incidents from the AI Incident Database. *Proceedings of the AAAI Conference on Artificial Intelligence, 39*(28). https://doi.org/10.1609/aaai.v39i28.35163

Pustozerova, A., Bagdasarian, E., Beurer-Kellner, L., et al. (2026). *Beyond predictable paths: Redefining AI security incident reporting for agents* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2609.24515

Salwei, M. E., Davis, S. E., Reale, C., et al. (2025). Human-centered design of an artificial intelligence monitoring system: The Vanderbilt Algorithmovigilance Monitoring and Operations System. *JAMIA Open, 8*(5). https://doi.org/10.1093/jamiaopen/ooaf136

Sengul, D., & Sarıkaya, M. E. (2026). Loss of containment in a socio-technical AI system: Evidence-filtered fuzzy bow-tie modelling of the 2026 OpenAI-Hugging Face agent incident. *Systems, 14*(11), 1495. https://doi.org/10.3390/systems14111495

Sidhu, H. K., Scholefield, R., Annan, N., et al. (2026). *Open problems in AI incident governance* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2607.05163

Stavropoulou, C., Doherty, C., & Tosey, P. (2015). How effective are incident-reporting systems for improving patient safety? A systematic literature review. *The Milbank Quarterly, 93*(4), 826-866. https://doi.org/10.1111/1468-0009.12166

Verbakel, N. J., Langelaan, M., Verheij, T. J. M., et al. (2015). Effects of patient safety culture interventions on incident reporting in general practice: A cluster randomised trial. *British Journal of General Practice, 65*(634), e319-e329. https://doi.org/10.3399/bjgp15x684853

Watari, T., Nishizaki, Y., Tokuda, Y., et al. (2023). Safety culture survey among medical residents in Japan: A nationwide cross-sectional study. *BMJ Open Quality, 12*(4), e002419. https://doi.org/10.1136/bmjoq-2023-002419

Wei, K., & Heim, L. (2025). *Designing incident reporting systems for harms from general-purpose AI* [Preprint]. arXiv. https://doi.org/10.48550/arxiv.2511.05914

Wei, K., & Heim, L. (2026). Designing incident reporting systems for harms from general-purpose AI. *Proceedings of the AAAI Conference on Artificial Intelligence, 40*(44), 38016-38029. https://doi.org/10.1609/aaai.v40i44.41139
