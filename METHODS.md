# Methods

This file explains how the findings were produced and checked, what could not be checked, and what a careful reader should keep in mind.

## Process

The research was carried out between December 3 and December 9, 2026, with AI assistance, under the author's direction.

1. **Parallel research (December 3 to 4).** Eight Claude agents each researched one or two topics under a shared protocol. The protocol treated every starting lead as unverified until confirmed in a primary source, required a status label on every material claim, and prohibited filling gaps from model memory. Tools included web search and page fetching; a legal research service for reading statutes, regulations, court opinions and dockets; and scite for finding papers, checking claims against citing literature, and verifying DOIs.
2. **Citation checks (December 4).** Every DOI in the draft (133) was checked with scite's verify_papers: all resolved, none carried a retraction, expression of concern or other editorial notice, and none appeared on scite's predatory-journal list. Include and exclude decisions for each paper were recorded with reasons and provenance; they are in [data/citations.csv](data/citations.csv). In that file, the provenance column records how each source was first found: scite_mcp (the scite literature service), web_search, user_supplied (named in the research request) or other:model_memory (suggested from the model's background knowledge and then checked); every row was verified or excluded on its own record.
3. **First verification pass (December 4).** A separate agent that did no research rechecked the draft against its sources: 97 checks, of which 72 were confirmed, 13 needed correction, 11 were overstated and 1 could not be checked. None was rated high severity. All corrections were applied. Typical problems were quotations that were not verbatim, quotations over 25 words, and claims worded more strongly than their sources.
4. **Public revision (December 9).** Agents rewrote each topic for a public audience and, in the process, tried again to confirm every claim that had rested on a search snippet or secondary report, and checked every quotation that had passed through a summarizing fetch tool against the live page. Claims that still could not be confirmed were relabeled, moved to "Open questions," or dropped. Links to subscription legal databases were replaced with public sources (Cornell LII, eCFR, state legislature sites, the Federal Register, Justia and CourtListener).
5. **Second verification pass (December 9).** A fresh agent checked the public repository: 19 README claims against the findings files, 64 claims marked VERIFIED against their sources (61 held), 52 quotations word for word, every relative link and all 469 external links. It found 4 high, 9 medium and 22 low severity problems. The high ones were cross-file contradictions (OpenAI's notification count, the sourcing of the Cyber Safety Review Board dismissal, the denominator of one preprint statistic) and an internal log file left in the repository. All were corrected before release, as were the medium ones; low ones were corrected where a fix was clear. Of the external links, 77 returned HTTP 403 to automated checks because the sites block bots; 2 were broken and were replaced.

## What the status labels mean

VERIFIED means the primary source was read and supports the claim as worded. SECONDARY means a credible secondary source was read but the primary was not. UNVERIFIED means the claim could not be confirmed; it is kept only where it matters, with the reason. ESTIMATE marks a calculation or inference with its basis stated.

## Limits

- **AI review is not independent human review.** Both verification passes were run by instances of the same model family that did the research. They catch many errors, but they share blind spots. Human expert review of the legal and pharmacovigilance sections in particular would add value.
- **Access.** Several sites blocked automated reading during the work, including Reuters, Reddit, congress.gov, several publisher sites, the San Francisco Superior Court portal and some government pages. Where that mattered, the section notes below say what coverage was lost.
- **Absence claims.** Statements that nothing was found (for example, no ruling yet in a case, or no existing body that does what this proposal describes) are limited to the searches recorded below. They are not proof of absence.
- **Fast-moving facts.** Litigation, bills and developer disclosures were changing weekly in late 2026. Facts are current as of December 4, 2026 unless a later check date is given.
- **Allegations.** Complaints, press accounts of company statements, and critics' claims are reported as such, not as findings.
- **Copyright.** Third-party material appears only in short quotations for commentary and research.

## Section notes

Each note records the searches run, sources checked, sites or tools that failed, and what changed during the public revision.

### 01. Incidents


#### Searches and sources checked

The original research (December 3 to 4, 2026) searched for the Hugging Face incident, OpenAI's third-party notifications and misalignment reports, the Medicare Statistics Reporting Service incident and the Cloud Security Alliance notes on it, the LASST and California Attorney General suits, the AI Agent Incident Register, the Irregular evaluation incidents at Anthropic, Meta, OpenAI and Google, the UK AISI cyber range incident, Anthropic's "unintended model actions," the Trajectory Labs and Epoch AI episode, the WorkOS breach, Microsoft's Storm-0940 report, October 2026 attacks on hospitals, cloud platforms and cold chains, and 2025 baseline incidents (GTG-1002, Replit, EchoLeak, Amazon Q, Salesloft Drift). Primary pages read included the Hugging Face post; OpenAI's July 21 post, incident page, misalignment-report index and individual reports; METR's August 26 report; Anthropic's July 30, September 9, October 9 and October 23 posts; Meta's August 14 post; OpenAI's August 4 post; AISI's August 4 and October 23 posts; the Prime Minister of Australia's September 24 transcript; the LASST complaint; the California Attorney General's releases and complaint; Epoch AI's November 13 report; Microsoft's October 21 report; Anthropic's November 2025 report; Google Threat Intelligence's Salesloft Drift report; and AWS bulletin AWS-2025-015. The AI Agent Incident Register served as an index to primary sources, not as a source of facts.

#### Failures and coverage lost

Reuters returned HTTP 403 on its own site and on Yahoo, Morningstar and technology.org syndications; one syndicated copy (The Star, Malaysia) was reachable on December 9. Business Standard and The Standard (Hong Kong) syndications returned 403. CNN returned 451, Axios 403, and iTnews refused connections, so Google's on-record statements were read only through Al Jazeera's report. The Georgia Secretary of State's release is behind a Cloudflare challenge and could not be read; the state's position is taken from WTOC. The Department of the Prime Minister and Cabinet's rapid review page rendered empty earlier, and the full review report is unpublished. The Internet Archive is not available to the fetch tool. RubyGems' own incident update was not located. The Midpage legal database had no record of the LASST case (ends about November 13, 2026), and no ruling in any of the suits was found by press search on December 9, 2026. Chinese developers and Mistral were not searched.

OpenAI's incident page renders its dated timeline in collapsed sections that the summarizing fetch tool did not see; the page source was downloaded and its text extracted directly, which surfaced the dated September 30 update.

#### Verified or changed in this pass (December 9, 2026)

Upgraded to VERIFIED from a primary source: the over-100 notification count and the 50-petabyte review volume (OpenAI's own incident page, update dated September 30, as of September 26; previously treated as a single unreachable Reuters report); the 147,451-row and 1,489-record dashboard incident (OpenAI misalignment report, previously known only through the register); the GTG-1002 designation (Anthropic's full report PDF); the WorkOS breach (WorkOS bulletin of November 6, previously register-only); Trajectory Labs' identification of Gemini 4 Argon and its November 2 pause (Trajectory's own post); the May 13 to 26 precursor at OpenAI (OpenAI's technical report PDF, previously known through the LASST complaint); the HPIM and GPT-5.6 Sol shares of attacking agents (METR); EchoLeak's authors (arXiv).

Recorded as SECONDARY: Reuters' over-100 report (syndicated copy); Google's Irregular incident (Al Jazeera and Reuters); the Georgia Secretary of State's position (WTOC); RubyGems details (SecurityWeek); Wikimedia's report (Reuters via Khaleej Times); Replit (Fortune); the Australian rapid review's 18 recommendations (IDM).

Corrected: Epoch's incident dates are October 20 to 26, not October 20 to 30; Epoch's report does not name the model, which comes from Trajectory, and neither source mentions OpenRouter, so that detail was dropped; "five failures" became Trajectory's five listed contributing causes and was not used. METR's spoofing figure is "over 7%." The California Attorney General figure uses the complaint's "over 80" and "just 27." The Prime Minister's list of other possibly affected systems is paraphrased because the transcript's wording differs from the earlier summary. Replit's CEO described product changes rather than promising a postmortem. RubyGems package counts vary across outlets and are reported as a range.

Dropped as trivial or unconfirmable: the Wikipedia statement that Hugging Face reported to the FBI; an OpenAI apology reported by ABC; Senator Warren's October 27 letter (register only); Microsoft's November 25 follow-up naming six groups (press only); AISI's audit of about 40,000 transcripts (search snippet only; AISI's own October 1 post does not mention it). AISI's reported notices to UK cyber authorities and US CAISI moved to Open questions.

Quotes: all six quotes and all inline quoted phrases in 01-incidents.md were confirmed word for word against the downloaded page text or extracted PDF text on December 9, 2026. Anthropic's "had not previously detected" sentence was restored with "previously" and ends where the source sentence continues. No fact was found to have changed after December 4, 2026; OpenAI's notification count was already over 100 before that date, and the incident page still carries the older "dozens" sentence.

### 02. The gap


#### Searches and sources checked

Statutes were read as official text on public sites: California Business and Professions Code sections 22757.11, 22757.13 and 22757.15 and Labor Code section 1107.1 (leginfo.legislature.ca.gov); New York General Business Law sections 1420, 1422 and 1427 and the original RAISE bill text, S6953-B (nysenate.gov); 430 ILCS 185 (ilga.gov). Earlier readings of these provisions, and of the New York session laws (2025 ch. 699, 2026 ch. 96) and Illinois Public Act 104-538, were made with a commercial legal research service; this pass re-read the public text directly and cites only public links.

Bills were read as introduced text: S. 5541 (GovInfo XML), H.R. 9477 (GovInfo HTML), Texas H.B. 1201 (Texas Legislature Online), New York S10701 (nysenate.gov), and, in the earlier pass, Louisiana S.B. 474 (engrossed PDF), Nebraska L.B. 1083 (introduced PDF) and Minnesota H.F. 4532 (revisor.mn.gov). Bill status was checked on December 9, 2026 through the Congress.gov public API (S. 5541, H.R. 9477, H.R. 11046), Texas Legislature Online, the Louisiana, Nebraska and Minnesota legislature sites, and nysenate.gov. The EU AI Act (Articles 3, 55, 73, 78 and 113) was read on EUR-Lex and on the artificialintelligenceact.eu mirror; the GPAI Code of Practice, Safety and Security chapter, was read on the same mirror.

Agency and organization pages read: Cal OES TFAIA reporting page; DFS press release of September 21, 2026 and the DIGIT frontier developer page; the Prime Minister of Australia's November 10, 2026 release; the Commission's Article 73 consultation page and AI Act whistleblower tool page; the CISA AI Cybersecurity Collaboration Playbook (PDF, text extracted) and press release; the House Homeland Security Committee release of November 18, 2026; AI Incident Database About page; OECD AI Incidents Monitor methodology; the CompanyScope and EE Labs registers; ic3.gov; the California Attorney General's complaint against OpenAI (PDF, text extracted). Commentary and press read: LaRoche (Lawfare), Bellan (TechCrunch), Kim (MIT Technology Review), Kovrr (Security Boulevard), DiMolfetta (Nextgov, two articles), Inside Privacy, IDM, Light Reading, Chicago Sun-Times, Cloud Security Alliance research notes of October 3 and November 11, 2026, SecurityWeek, DLA Piper. The Federal Register API was queried for CIRCIA documents published after September 1, 2026.

Web searches covered: the ROOT CAUSE Act and its sponsors; the Illinois signing date; Nebraska LB1083 status; final Commission Article 73 guidance; the Australian rapid review recommendation text; AIAAIC submission rules; the CIRCIA final rule; the CISA playbook scope; DIGIT implementation.

#### Failures and coverage lost

Congress.gov web pages, BillTrack50 and Security Boulevard returned 403 or bot challenges to direct requests; Congress.gov data was obtained through its public API instead, and the Kovrr quote was confirmed by an exact-string check through a fetch tool rather than raw page text. GovInfo has not yet published H.R. 11046, so its provisions rest on the committee release and Nextgov. The Department of the Prime Minister and Cabinet site returned empty content, so the exact wording of the Australian reporting recommendation rests on secondary reports (IDM, Light Reading, CSA); the Prime Minister's release was read as the primary source for acceptance and general content. AIAAIC pages and the AI Incident Database submission form rendered navigation only, so their submission rules remain unconfirmed. The official Commission PDF of the GPAI Code was not read; an unofficial mirror was. Louisiana, Minnesota and Nebraska bill texts were not re-read in this pass. No source was found for whether any developer has filed under SB 53.

#### Verified or changed in this pass

Upgraded: Nebraska LB1083 status (official history confirms indefinite postponement April 17, 2026; introducer is Storer); Illinois signing date (July 6, 2026, SECONDARY from consistent press reports); CISA playbook scope exclusion of AI safety harms (playbook text); AI Act whistleblower tool description (Commission page; the earlier launch date was not confirmed and was dropped); CIRCIA status (OMB submission October 1, 2026, SECONDARY; no final rule in the Federal Register as of December 9, 2026); AI-ISAC status (Nextgov read, SECONDARY); UK AISI incident report (confirmed by the separate verification pass of December 3, 2026). Kept SECONDARY: MITRE ATLAS anonymized sharing; Digital Omnibus deferral dates; Australian "mandatory, time-bound" wording. Moved to open questions: AIAAIC and AIID submission rules; final Article 73 guidance; Australian recommendation wording. Dropped: the lapse and extension of 2015 cyber information-sharing liability protections (snippet only, not material).

Identified: the ROOT CAUSE Act is H.R. 11046, introduced November 17, 2026 by Rep. Luttrell with Rep. Torres as original cosponsor, referred to House Homeland Security, no text published as of December 9, 2026. The committee announcement is dated November 18.

Corrected or refined: Texas HB 1201 applies its reporting duty only to incidents discovered on or after January 1, 2028 (effective date September 1, 2027), and reaches developers regardless of headquarters where the model or incident has a Texas nexus. Illinois's first annual report is due by January 1, 2029. S. 5541 gives affected organizations defined roles (voluntary submission of documents and testimony, a discretionary party participation system limited to factual input, and confidential near-miss reports) but no right to request a review or review a draft report; its litigation shield is written for voluntary submissions under section 3(i)(2) and is not expressly extended to near-miss reports. H.R. 9477's near-miss category is defined as incidents prevented only by third-party conduct, user incapacity or fortuity. The New York S10701 anti-evasion text reads "monitoring, incident-review, investigation, or recordkeeping practices." METR's investigation is described as having no direct participation by Hugging Face beyond use of its published timeline, per the verification pass. The California AG complaint's "over 80" figure is cited from the complaint, not press. The DIGIT page states public reporting applies "once in effect."

Quotes: six quotes in the findings file were confirmed word for word, five against raw page or statute text and one (Kovrr) by exact-string fetch check. Quotes over 25 words were trimmed. No fact was found to have changed between December 4 and December 9, 2026: S. 5541, H.R. 9477 and H.R. 11046 show no action since referral, Texas HB 1201 shows only filing, the CIRCIA rule is unpublished, and no final Article 73 guidance was found.

### 03. Aviation model


#### Searches and sources checked

Statutes and regulations (49 U.S.C. §§ 1111, 1113, 1131, 1135, 1154; 42 U.S.C. § 7412(r)(6); 14 C.F.R. § 91.25; 49 C.F.R. §§ 831.4, 831.11, 831.13, 835.2; Executive Order 14028) were read in current versions through a commercial legal research database on December 3, 2026 and are cited to public Cornell LII, eCFR and Federal Register links. Chiron Corp. v. NTSB, In re Air Crash at Lexington and Benavides v. Tesla were read in full text in the same database; the Chiron quotations were independently rechecked word for word. Case-law searches covered the admissibility of NTSB Board reports versus factual reports; several further district court decisions surfaced (Paulsboro, Lidle, Cessna 208, Sioux City and others) but were not read or relied on.

Web sources read in full or as extracted text on December 3, 2026: the NASA ASRS Program Briefing (data through December 2025) and ASRS immunity page; the NTSB Annual Report to Congress 2025 and Safety Recommendations page; the ICAO March 27, 2026 news release, the 2008 ICAO working paper AIG/08-WP/4 and an ICAO safety-management training deck; EUR-Lex Regulation 376/2014; MIT News on Barnett and Reig Torra; the IATA March 9, 2026 release; Boeing's 57th Statistical Summary; SKYbrary on CAST; EPA OIG report 22-N-0056; CRS R49292; NSPE, Safety+Health and congressional pages on CSB funding; the CSB November 12, 2026 release; the DHS April 2, 2024 release and CISA CSRB page; the CFR publication of Tarah Wheeler's testimony; Nextgov/FCW on the ROOT CAUSE Act; GovInfo text of S. 5541; Lawfare (LaRoche); arXiv papers by Wei and Heim, Ezell et al., and Dehghantanha and Homayoun; the OUP page for Chatzipanagiotis; the CSET page; Shneiderman's 2017 slides and 2023 Maryland Today op-ed. Literature checks used a citation-verification database to confirm the existence and metadata of all DOIs cited.

#### Verification and changes in this pass (December 9, 2026)

Upgraded to VERIFIED from a primary source:
- AC 00-46F issue date (April 2, 2021, status Active), from the FAA advisory circular listing page.
- CAST 83% decline in U.S. commercial fatality risk, 1998 to 2008, from the FAA's August 2, 2018 article, which credits CAST "along with new aircraft, regulations, and other activities." The same article supplied the 2010 to 2025 goal of a further 50% reduction and a 95% decline in fatalities per 100 million passengers.
- The January 20, 2025 DHS memorandum terminating all advisory committee memberships: the scanned memorandum (Immigration Policy Tracking Project copy of the DocumentCloud original) was read by OCR. It does not name the CSRB; its application to the CSRB was confirmed by the January 29, 2025 letter from Senator Gary Peters (Senate HSGAC website), read as extracted text.
- ICAO Annex 13 purpose clause: the thirteenth edition (July 2024), hosted by the Swedish Accident Investigation Authority, was read as extracted text. Paragraph 3.1 matches the wording previously quoted from the 2008 working paper; paragraph 3.2 now requires an independent investigation authority; paragraph 5.4.1 now uses mandatory language. The prior "paragraph numbering unverified" flag was removed.
- Shneiderman (2016) PNAS: full text read on pnas.org (free access). Confirms the phrase "National Algorithms Safety Board" (and once "National Algorithm Safety Board"), the investigate-only, no-regulation design, the industry-led voluntary start, and the flight-data-recorder logging analogy.
- "Cascade of security failures": confirmed in the chair letter of the CSRB Microsoft report (dated March 20, 2024), read as extracted text from CISA.
- Trey Herr's subpoena recommendation: confirmed in his January 17, 2024 testimony PDF, read as extracted text.
- FAS AI Incident Reporting Hub proposal: page read; authors and date added.
- P.L. 119-103 as the continuing resolution through December 11, 2026: confirmed by CRS R49353 on congress.gov.
- ROOT CAUSE Act: located on congress.gov as H.R. 11046 (Luttrell, introduced November 17, 2026, one cosponsor, referred to House Homeland Security; no text posted as of December 9, 2026).

Kept as SECONDARY: the Barnett and Reig Torra per-boarding figures. The publisher page (ScienceDirect) presented a CAPTCHA, which was not attempted; the citation database had no full text; no open copy was found. The RePEc abstract was read and confirms the paper's subject and its trend conclusion but not the figures. MIT News was reread and gives the figures, with one internal inconsistency in a period label. The CAST 80% original goal also remains secondary (SKYbrary).

Corrections made: the prior draft said Nextgov reported the CSRB "has sat vacant since" its dismissal; Nextgov actually says the administration "emptied" the board. The file now states that no public record of reconstitution was found as of December 9, 2026. The prior draft described the 1 in 80 million figure as applying to "top-tier countries including the U.S."; MIT News says it applies to each of the two lowest-risk groups, so the U.S. attribution was removed. The CSRB dismissal is now cited to the memorandum and the Peters letter rather than to TechTarget.

Quotes: the Wheeler (CFR), LaRoche (Lawfare), Wei and Heim, Ezell et al., Dehghantanha and Homayoun, and Nextgov phrases were confirmed word for word on the live pages. The LaRoche sentence begins "And developers," so the quote is bracketed "[D]evelopers." Ezell et al.'s "poor incentives to share" appears only as a table entry ("poor incentives to share some findings"), so it is paraphrased. Chatzipanagiotis's wording could not be rechecked (OUP served a bot challenge, not attempted; no indexed full text), so all of it is paraphrased without quotation marks. The EU Regulation 376/2014 definitions, the IATA investigation-compliance sentence, the CSB "citations or fines" phrase and the Safety+Health budget justification are paraphrased.

Dropped as trivial or unverifiable snippets: historical NTSB acceptance-rate pages from 2008 to 2009; House Homeland Security Chair Garbarino's March 2025 letter; ProPublica on SolarWinds; the Fast Company article on AI accident investigators; an Ada Lovelace Institute-affiliated monitoring paper. The SolarWinds point now rests on the Wheeler and Herr testimony.

Facts changed after December 4, 2026: on December 9, 2026 the House passed a stopgap through March 19, 2027 (344 to 74); the Senate had not acted and was pursuing a broader package (The Hill, December 9, 2026). Congress.gov showed no further action on S. 5541 or H.R. 11046 as of December 9, and web searches that day found no CSB or CSRB development after December 4 (searches only; not a complete review of either agency's releases).

Moved to Open questions: Barnett figures from the paper itself; AC 00-46F waiver paragraph number (9.c versus 12); CAST 2010 to 2025 outcome; current CSB backlog; H.R. 11046 text; CSRB reconstitution; causal attribution of aviation safety gains.

#### Tool and site failures

- FAA document PDFs and some FAA pages returned HTTP 403 to the automated fetch tool; the FAA listing and newsroom pages were read in an ordinary browser. The AC 00-46F PDF itself is served only as a download and was not read, so the waiver paragraph number remains unresolved.
- ScienceDirect (Barnett paper) and Oxford Academic (Chatzipanagiotis) served bot challenges; neither was attempted. PubMed Central served a CAPTCHA in the earlier pass; PNAS's own page was readable in a browser.
- The Federal Register redirected automated requests to an unblock page, so the CSRB establishment date is cited to the DHS February 3, 2022 release instead.
- The ICAO Annexes are sold by ICAO; the thirteenth edition was read from a copy posted by a national investigation authority.
- Several pages were first read through a fetch tool that summarizes content; every quotation retained in the findings file was checked against extracted text, the legal database's verbatim text, or the live page in a browser.

### 04. Pharmacovigilance model


#### Searches and sources checked

The original research (December 3, 2026) ran web searches on FAERS and AEMS report volumes and the AEMS launch, 21 C.F.R. 314.80, the WHO-UMC causality system, the Naranjo scale, FDA Sentinel and FDAAA section 905, algorithmovigilance (npj Digital Medicine 2024, Vanderbilt VAMOS and the ADVANCE Center), FDA's 2025 and 2026 requests for comment on AI-enabled devices, Cloudflare Web Bot Auth and signed agents, and Visa and Mastercard agent payment protocols. Pages read included FDA's AEMS program page, AEMS dashboard FAQ, Submission Statistics, MedWatch and FAERS-by-year pages; the Cornell LII text of 21 C.F.R. 314.80; the WHO-hosted WHO-UMC PDF (text extracted); the Sentinel 2022 to 2024 assessment PDF (text extracted); the govinfo text of Pub. L. 110-85; RAPS and CIDRAP coverage of AEMS; Vanderbilt, VUMC News and Healthcare Innovation pages on VAMOS; FDA's September 2025 request for comment; the Arnold & Porter summary of FDA's August 2026 discussion paper; arXiv abstracts for Chan et al. (two papers), Zhang et al. and HANSARD; the IETF Datatracker page for the Web Bot Auth draft; two Cloudflare blog posts; Visa's investor-site press release; and the OpenTelemetry GenAI agent-spans specification on GitHub. Literature was screened and checked with scite (verify_papers on about 40 references, search_literature, check_claim and read_fulltext) and the Europe PMC REST API for abstracts.

#### Tool failures and coverage lost

NCBI Bookshelf, some PMC pages and PubMed returned reCAPTCHA or cookie walls, in both the original research and this pass; the LiverTox Naranjo page was therefore never read, and Naranjo band wording rests on Lexow et al. (2021, full text) and Zaki (2011). The Uppsala Monitoring Centre's copy of the WHO-UMC PDF is behind a login; the identical WHO-hosted copy was used. Full text for most Drug Safety and Wiley papers was license-restricted in scite, so several figures rest on abstracts, as marked. The AEMS public dashboard is an interactive Qlik application and could not be queried by fetch, so no all-product calendar-year count was obtained. In this pass, the Sentinel assessment PDF returned HTTP 403 to a direct download but was retrieved through the fetch tool and its text extracted locally; Mastercard's "agentic commerce framework" story page returned HTTP 403 to both direct download and the fetch tool, so the Agent Pay and Web Bot Auth link rests on Cloudflare's blog. Pages were read as raw HTML or extracted PDF text wherever possible, rather than through a summarizing fetch tool, so that quotations could be matched character for character.

#### Verified or changed in this pass (December 9, 2026)

Upgraded with primary sources: (1) AEMS launch details, now verified against FDA's own March 11, 2026 press release, which had returned a 404 in the original research but loaded in this pass; the 6 million reports, $37 million and $120 million figures are now cited to FDA directly. (2) A current annual count: FDA CDER's Office of Surveillance and Epidemiology 2025 Annual Report (file dated September 1, 2026) gives 2.05 million AEMS reports processed in 2025 and over 32.4 million in the database as of December 2025; it also updates Sentinel scale to over 1.5 billion person-years and 541 million identifiers. (3) Mastercard Agent Pay (previously search-snippet only): Agentic Tokens and agent registration confirmed from Mastercard's April 29, 2025 press release; Agent Pay's use of Web Bot Auth confirmed as Cloudflare's statement (October 24, 2025 blog). (4) Merlet (2026), previously abstract only and unreadable on Research Square: full preprint PDF read; the 1.0% figure is 17 of 1,718 incidents, 3.9% of 440 where the organization is identifiable, news media first in 89.1%, and the author's own limitation that the database over-represents media-covered incidents was added. (5) FDA's August 18, 2026 generative AI device discussion paper, previously known only from a law firm summary, read directly; correction: the paper does contain a section on agentic AI systems as possible devices, though it does not address adverse event reporting or third-party harms. (6) Neininger et al. (2022) reliability figure now carries its sample size (four raters, 14 patients).

Facts that changed after December 4, 2026: FDA's Submission Statistics page (now current as of December 8, 2026) adds November 2026, raising the 2026 AERS total from 1,823,723 (January to October) to 1,998,856 (January to November). The Web Bot Auth draft was still version 01 and HANSARD still version 1 on December 9, 2026.

Quotes confirmed word for word against live pages or extracted text: WHO-UMC (two passages), all six AEMS FAQ phrases, the FDA press release phrases, Pitts in RAPS, 21 C.F.R. 314.80(c)(1)(i) and (l), Hazell and Shakir and García-Abeijon (Europe PMC abstracts), Embí (full text via scite), Salwei and Balendran (abstracts), Chan et al. (two arXiv abstracts), HANSARD (abstract and HTML full text), IETF draft Section 4.1, Cloudflare (two posts), Visa, Mastercard, the FDA 2025 request for comment, the FDA 2026 discussion paper, the OpenTelemetry attribute definition, and the Sentinel beta-blocker sentence. Paraphrased rather than quoted: Chan et al.'s "Visibility into AI Agents" phrase, and the "prove the connection" and "uncertainty into certainty" items from the WHO-UMC table, which appear as table cells rather than sentences.

Dropped: FDA's MedWatch description (exact wording not found on the live page and not needed), the NIH LiverTox snippet on Naranjo bands (never readable) and the note that Zaki prints the definite band as ">9" (trivial typesetting point). Moved to open questions: whether the May 2026 MAUDE, food and tobacco migrations to AEMS were completed; Mastercard's own description of its authentication layer; the PRR threshold attribution to Evans et al. (full text not read). Bibliographic details for Bergvall et al. (2014) and DuMouchel (1999), previously from memory, were confirmed through scite metadata. The proposed two-axis causality scale is presented under its own heading as the repository author's proposal, with HANSARD's evidentiary tiers (E0 to E3) and its separation of cause, responsibility and accountability described as the nearest prior work, based on reading HANSARD's HTML full text.

The same agent that drafted this file performed these checks; no independent review of this pass was done.

### 05. Legal issues


#### Searches and sources checked

Case law, statutes and regulations were read through a commercial legal research database (Midpage) that returns verified quotations from the full text; every authority is cited in the findings file to a public copy (CourtListener, Justia, Cornell LII, eCFR, leginfo, nysenate.gov, the Federal Register). The first pass (December 3, 2026) read the breach-privilege line (Capital One magistrate and district opinions, Wengui v. Clark Hill, Rutter's ECF No. 95, Samsung, Lakeview, Snowflake), liability and speech cases (Van Buren, Garcia v. Character Technologies, Mobley v. Workday, Keene, Starbuck), standing cases (Kwikset, California Medical Association v. Aetna, Weatherford, TransUnion, Clapper, Alliance for Hippocratic Medicine), preservation cases (OpenAI copyright MDL orders, Flexport v. Freightmate, Google Play Store, Mayday Health), defamation cases (Milkovich, Bose, Suzuki) and Birbrower, plus the statutes and rules listed in the Sources section. Pleadings read in full: the LASST complaint and the California Attorney General's complaint (PDF text extracted locally). Web pages read: the Attorney General's press release, the Transparency Coalition article, nysenate.gov S10701, the Colorado Bar Association reproduction of Colo. RPC 5.5, and Future of Privacy Forum and TechTimes articles on the Great American AI Act.

In this pass (December 9, 2026), every case holding restated in the file was re-read: both Capital One opinions, Wengui, Rutter's ECF No. 95, Samsung, Lakeview (March 27, 2025), Snowflake (July 1, 2026), Garcia (opinion and docket), Kwikset, Aetna, Weatherford, TransUnion, Clapper, Alliance for Hippocratic Medicine, Van Buren, Mobley, Flexport, Google Play Store, Mayday Health, Keene, Starbuck, Milkovich, Bose, Suzuki, Birbrower, and the OpenAI MDL orders of May 13, 2025, December 2, 2025, January 5, 2026 and March 25, 2026. Statutes re-read: 49 U.S.C. § 1154, 42 U.S.C. § 299b-22, 42 U.S.C. § 7412(r)(6)(G), 26 U.S.C. § 4911, N.Y. Gen. Bus. Law § 1427, Cal. Bus. & Prof. Code § 22757.13, and 2026 Cal. Stat. ch. 179. Other statutes and rules (Cal. Civ. Code §§ 47 and 1714.46, Penal Code 502, CCP 425.16, 18 U.S.C. § 1030, Fed. R. Civ. P. 37, 26 C.F.R. § 56.4911-2, 26 U.S.C. § 501, N.Y. Gen. Bus. Law § 1422, Cal. Rules of Court 9.47 and 9.48, 22 NYCRR 523.2 and 1200.0, EO 14365) rely on the December 3 read, and the findings file gives that date.

Later-development checks (December 9, 2026): web searches for rulings, demurrers, removal or hearings in LASST v. OpenAI and People v. OpenAI; docket searches for both cases and for any federal removal; web and federal docket searches for any Justice Department suit against SB 53, the RAISE Act or other state AI laws (including a review of United States v. California and United States v. New York filings in 2026, none of which concerned AI); a search of the Snowflake MDL for later orders; a search of the OpenAI MDL for later preservation or spoliation rulings; and status checks on the Great American AI Act and Commerce's section 4 evaluation. The DOJ xAI press release, the Governor's SB 813 signing release, the nysenate.gov S10701 page, the FPF article, the AG press release and complaint, and the LASST complaint were re-read; the last five were downloaded and searched for exact strings rather than read through a summarizing fetch tool.

#### Failures and coverage lost

- The San Francisco Superior Court online case portal requires a human verification step; it was not used, so the LASST and People v. OpenAI dockets were not checked directly. The legal research database's California trial-court coverage ends about November 13, 2026, and it cannot retrieve San Francisco Superior Court dockets. "No ruling found" in either case is therefore an unproven absence.
- leginfo.legislature.ca.gov returned HTTP 403 to the fetch tool for the SB 813 bill pages; the chaptered text was read from the legal research database instead, and the bill number and signing date from the Governor's release.
- The DOJ press release was read only through a summarizing fetch tool; its title, date, the law challenged and the Equal Protection claim were confirmed, but no direct quote is used.
- The ABA Model Rules site returned 403 in the first pass; the Restatement (Third) of Agency, California RPC 5.5 and Colorado's 2024 remote-practice comment were not available and were not read.
- Delaware trial-court coverage in the legal research database is thin, which limits the search for other AI defamation rulings.

#### Verified or changed in this pass

- An earlier version said none of the federal bills described victim intake; that was corrected to describe these provisions precisely. Capital One's district judge stated it conducted "plenary, de novo review" (the file also notes the court reviewed the objections primarily under the "contrary to law" standard, which the opinion itself says); Lakeview's reports were compelled because they were primarily regulatory root-cause reports that would have been prepared regardless of litigation, with "no work product to waive" and the waiver question left open; Bose expressly did not decide public-figure status, so the file says "if developers are treated as public figures."
- Corrected the Section 230 description: the Keene opinion does not discuss Section 230 at all; Starbuck declined "a deep dive into those novel issues" and decided the motion under established defamation law.
- Corrected the Clapper quotation to the Court's wording ("nonimminent"), and attributed Flexport's "OpenAI inputs, outputs, and response logs" phrase to the plaintiff as quoted by the court; the court's own finding is that deleted material included prompt-engineering files. Flexport's order is dated September 16 and filed September 17, 2026; Garcia's opinion was signed May 20 and entered May 21, 2025.
- Upgraded: SB 813 bill number and September 9, 2026 signing (Governor's release; chaptered text); DOJ's April 24, 2026 intervention in xAI's Colorado challenge (DOJ release); Judge Stein's January 5, 2026 order affirming the 20-million-log production orders (opinion read); NY S10701, whose bill text confirms the confidentiality cross-reference, the seven-day reporting duty, an anti-evasion clause barring developers from structuring monitoring or recordkeeping to avoid detecting or reporting incidents, and a September 18, 2026 action "recommit, enacting clause stricken."
- New after December 4, 2026: the Snowflake MDL order of December 8, 2026 (sanctions for obstructing searches for CrowdStrike investigation documents; disclosure of other investigative firms' engagements ordered). No ruling was found in LASST v. OpenAI or People v. OpenAI, and no DOJ suit against SB 53 or the RAISE Act, through December 9, 2026.
- Kept SECONDARY: the Great American AI Act description (FPF analysis confirmed word for word; draft text not read).
- Moved to open questions: the LASST case number (appears only in an unread tracker); Commerce's section 4 list; a single secondary report of a Task Force merger in October 2026; Colorado's 2024 remote-practice comment; the Restatement of Agency.
- Dropped as trivial or out of scope: three breach-privilege cases found but not read (Leonard v. McMenamins, American Medical Collection Agency, OTR Transportation); the CSRB dismissal (its home is 03-aviation-model.md); SB 53 and RAISE deadlines (home 02-the-gap.md); Hugging Face incident detail and the OpenAI "dozens of third parties" notification statement (home 01-incidents.md); the Mobley quotation, which could not be confirmed word for word in this pass.
- Quotes: all six quotes in the findings file were confirmed word for word, five against full opinion text in the legal research database and the Bonta quote against the downloaded press release.
- A Texas Attorney General suit against OpenAI (filed October 23, 2026, Collin County) surfaced in docket searches; press reports describe it as a consumer-protection and child-safety case unrelated to autonomous agents, so it is not included.
- No spending in this pass.

### 06. Academic literature


#### Searches and sources checked

The primary tool was the scite literature service (search_literature, verify_papers, check_claim, citation_graph and read_fulltext). The original searches, run December 3, 2026, covered incident reporting effectiveness in patient safety; adverse event reporting for AI; "algorithmovigilance"; AI incident databases and taxonomies (from 2022); title lookups for the agent visibility, identity and infrastructure papers, the OECD and CSET reporting papers, and Wei and Heim; ASRS evaluation studies (which returned mostly ASRS data-mining papers); just culture interventions and reviews; and evaluation awareness in language models (from 2025). DOI lookups were run for every paper cited.

Bibliographic gaps were filled from Europe PMC REST records (Hazell and Shakir, Stavropoulou et al., Macrae), the PubMed Central full text of Barach and Small, Crossref metadata (Gailmard et al., Chan et al. on visibility, OECD 2025), arXiv abstract pages (Needham et al., Wei and Heim, Chan et al. on IDs and infrastructure, Hua et al.), the CSET publication page, the AHRQ PSNet summary of Macrae, and the NASA Technical Reports Server (NTRS) API.

Citation-graph runs (December 3, 2026) traced references out of Gailmard et al., Wei and Heim (arXiv and AAAI versions), Balendran et al. and McGregor (315 edges); references out of Ezell et al. (40 edges); and citers of Gailmard et al., Wei and Heim, CSET and OECD 2025 (53 edges).

check_claim was run on six claims against the open corpus and then scoped to the core papers; scoped runs were used because open-corpus matching returned off-topic papers. Each scite "contrasting" label was checked by reading the excerpt; two were misclassifications.

#### Failures and coverage lost

- scite withheld full text and citation snippets for most closed-access papers (Milbank Quarterly, BMJ Quality & Safety, Drug Safety and several others). Many findings rest on abstracts, and the findings file says so.
- scite read_fulltext returned no text for Hazell and Shakir, Needham et al., Macrae and Eisenbraun.
- The BMJ Quality & Safety site returned HTTP 403 for Macrae's article page and for the free PDF that Europe PMC lists through Unpaywall. A proxied library copy found by web search was not used.
- The SMU Scholar repository returned HTTP 403 for Eisenbraun (1980).
- PubMed returned a cookie wall; PubMed Central returned a browser check to the fetch tool, though a direct request succeeded. The Europe PMC full-text XML endpoint for PMC1117768 returned HTTP 500.
- The AAAI proceedings site and OpenReview blocked automated reading.
- NTRS keyword searches by report number and title returned no records; the author search returned 25 Reynard records, none of them RP-1114.
- The citation graph covers only DOI-resolved references; Gailmard et al. resolved one reference and McGregor four. Absence of an edge is not proof of absence of a citation.
- The fetch tool summarizes pages and declined to reproduce long abstracts. Quotes were confirmed by targeted exact-string checks, by scite's stored abstract text, or by direct text extraction.

#### Verified or changed in this pass (December 9, 2026)

- The scite tools were available. verify_papers was re-run on 40 DOIs covering every DOI-bearing paper cited in the findings file except the Wei and Heim preprint, which was verified on December 3 (all verified, no retraction, correction or concern notices, no predatory-journal flags), and citation tallies were refreshed. Several tallies rose slightly since December 3 (for example Macrae 450 citing publications, Mitchell et al. 396).
- check_claim was re-run on the six claims, scoped to 15 core DOIs. It returned the same stating and contrasting statements as on December 3. The findings file keeps one supporting and one contrasting statement per claim.
- Quotes confirmed word for word: Stavropoulou et al. (Europe PMC abstract: "We did not find strong evidence that IRSs performed better than other methods."), Hazell and Shakir (Europe PMC abstract), Barach and Small (PubMed Central full text extracted and searched directly, including "over 500 000", "over 30 000" and the 50% to 96% range), Liukka et al., Ezell et al., Knecht et al., Gailmard et al., Gomez et al., Sidhu et al., Sengul and Sarıkaya, Balendran et al., Hua et al., Verbakel et al. and Mills and Reiss (scite abstracts), Chan et al. on IDs and Needham et al. (arXiv abstract pages). Hyphens replace en dashes inside quoted numeric ranges (for example "82-98%") to meet the repository's punctuation rule.
- Macrae (2016): a further attempt to read the article failed (see above). Its argument is now described from the AHRQ PSNet summary and marked SECONDARY.
- NASA RP-1114 (Reynard et al., 1986): a further NTRS search failed to identify it. It was moved to Open questions and is not cited as a source.
- Merlet (2026): the full preprint was read (see the 04 notes). The self-disclosure figure is 17 of 1,718 incidents (1.0%), or 3.9% of the 440 where the organization is identifiable; 1,482 is the number of classified incidents used for the loss-of-control analysis, not the self-disclosure denominator. The 55.3% to 86.7% autonomy gradient covers the 178 incidents with a CSET autonomy code. It remains an unreviewed preprint.
- CSET, Dixon and Frase: the publication date, previously uncertain, was confirmed as January 2025 from the CSET publication page, and the independent-investigative-agency recommendation was confirmed as a short exact fragment.
- El-Gazar et al. (2020): on rereading the abstract, the paper reports an association between perceived just culture and willingness to report. The findings now say so rather than presenting the paper only as evidence of a research gap.
- Hua et al.: full author list confirmed from arXiv (Hua, Qin, Marks and Nanda).
- Dropped as outside this file's scope or as duplicates of another file's material: alignment faking, in-context scheming and AI control papers (precursor behaviors belong in 09-catastrophic-risk.md); Nguyen et al. and Ahlqvist et al. on evaluation awareness; Leape (2002), Pham et al. (2010), Benn et al. (2009), Fukuda et al. (2010) and Sujan (2015), which were background or quote-only and not needed; the Reason and Dekker books, which are not cited here; the Liukka detail on reports awaiting analysis (12.7% to 14.9%), which was not re-read.
- No facts were found to have changed after December 4, 2026. No new editorial notices appeared on any cited paper.

### 07. Community discourse


#### Searches and sources checked

Retrieval ran on December 3 to 4, 2026, with a second pass on December 9, 2026 (America/Denver).

- **Hacker News.** Algolia search API, stories created after January 1, 2026, for: "Hugging Face OpenAI"; "OpenAI agents Hugging Face breach"; "rogue agent"; "AI agent incident"; "AI incident reporting"; "NTSB AI"; "AI agent escaped"; "OpenAI agent breach"; "AI safety board"; "SB 53 incident" (no hits); "agent deleted production database"; "LASST OpenAI lawsuit" (no hits); and, in the second pass, "How do you report an AI breach" and "Rackp". Comment samples were read through the item API for the major threads. On December 9, points and comment counts for all sixteen tabulated threads were rechecked through the official Hacker News Firebase API, and the quoted comment and the summarized tptacek comments were re-read through the Algolia comment API.
- **LessWrong and Alignment Forum.** LessWrong search API for: "Hugging Face incident"; "incident reporting"; "NTSB for AI"; "AI incident investigation"; "NTSB"; "incident investigation"; "near miss reporting"; "near miss"; "rogue agents"; "agent containment failure"; "containment"; "incident database"; "OpenAI agents hacking"; "safety board"; "whistleblower incident"; "third-party investigation"; "Medicare OpenAI Australia"; "Wikimedia agents"; "algorithmovigilance"; "pharmacovigilance"; "incident response AI"; "SB 53". Post bodies and counts were read through the LessWrong GraphQL API. Alignment Forum coverage comes only from LessWrong's crosspost flag; no separate Alignment Forum search was run.
- **EA Forum.** Search API, GraphQL API and post pages; a domain-restricted web search for Hugging Face incident and incident-reporting posts.
- **Reddit.** JSON search on old.reddit.com and www.reddit.com (sitewide and r/MachineLearning, r/cybersecurity, r/netsec, r/LocalLLaMA, r/singularity); web searches restricted to or naming reddit.com.
- **Underlying article for one thread.** The Next Web article behind the "$100M" Hacker News thread was read through a summarizing fetch tool.

#### Failures and coverage lost

- **Reddit: no coverage.** On December 9, old.reddit.com redirected every unauthenticated JSON request to a login page, www.reddit.com returned HTTP 403, the summarizing fetch tool refuses the domain, and the web search tool rejected reddit.com as a domain filter. Earlier web searches returned no Reddit threads. A single search summary claiming Reddit commenters doubted the agents acted autonomously was never traceable to a thread and was dropped.
- **EA Forum: titles only.** Post fetches returned HTTP 429 and the GraphQL endpoint returned a bot-checkpoint page on both passes. Five titles are known from search listings; authors, karma and arguments are unknown.
- **Comment sampling.** Hacker News comment sentiment comes from the most-replied top-level comments in each major thread, not an exhaustive read. Thread coverage is limited to stories whose titles matched the search terms.

#### Verified or changed in this pass

- All six quotes were re-checked word for word: five against LessWrong post bodies from the GraphQL API, one against the Hacker News comment text from the Algolia API. All matched.
- Counts were refreshed on December 9, 2026. Hacker News points and comment counts were unchanged. LessWrong counts were unchanged except one post (Rosas) at 57 karma rather than 56; vote and comment counts were added for posts that lacked them.
- Summarized claims attributed to LessWrong authors (Mowshowitz on the wiki incident and on "a very different set of bills"; the Metaculus forecast of 36% and the 15 attorneys general preservation letter; the Turner, Scorah and Koch statements on external forensics and on Rep. Moran's bill; the clickyquack timeline of the AI Kill Switch Act) were matched against the post text. They remain the authors' claims and are labeled as such.
- The "Hugging Face is billing OpenAI $100M" claim was upgraded from unverified to secondary: The Next Web reports a request for $100 million of computing power and release of traces, not a bill or a cash demand. Hugging Face's own statement was not read.
- The tptacek legal argument was confirmed in substance from his comments (intent standards under federal computer-crime law; recklessness and negligence insufficient). The "Ask HN" reporting thread (1 point, 1 reply) and the Rackp "Show HN" (2 points) were confirmed by ID.
- Items dropped: the untraceable Reddit snippet. Items moved to open questions: factual claims made by commentators about OpenAI's internal knowledge and personnel actions.

### 08. Funding and independence


#### Searches and sources checked

The original research (December 3 to 4, 2026) ran web searches on: the Open Philanthropy rename to Coefficient Giving; Coefficient Giving's AI Governance RFP, Navigating Transformative AI fund and new-organization funding; Survival and Flourishing Fund 2026 deadlines; Longview Philanthropy, Schmidt Sciences, Founders Pledge, Astera, the Frontier Model Forum AI Safety Fund, UK AISI grants and NSF AI safety programs; AIUC, Munich Re, Testudo, Armilla, the Geneva Association and Swiss Re on AI incident and loss data; NTSB and Chemical Safety Board budgets; NASA ASRS cost and report volume; ISMP and Responsible AI Collaborative Form 990 data; AIAAIC funding; METR and AVERI funding and conflict-of-interest policies; and Consumer Reports independence policies.

Pages read in full or as extracted text included: the Coefficient Giving Substack post of September 9, 2026; the Manifund AI Safety Funder Bulletin of November 1, 2026; the AP report of the Coefficient Giving rename; Founders Pledge's frontier AI grantmaking write-up; the Astera residency page; the Frontier Model Forum AI Safety Fund page; the UK AISI grants page; the AIUC-led report (arXiv 2607.11999, full text extracted); the Geneva Association research summary (text extracted); NBC News and Reinsurance News insurer coverage; NTSB FY2026 and FY2027 budget submissions and the CSB FY2027 request (text extracted); King & Spalding on CSB FY2026 appropriations; the ASRS Program Briefing; ProPublica pages for ISMP and the Responsible AI Collaborative; the AI Incident Database funding post; METR's funding update, risk-assessment approach and conflict-of-interest policy; Miles Brundage's AVERI launch post; Fortune's AVERI article; and eCFR text of 49 C.F.R. § 831.11 and 17 C.F.R. § 210.2-01. Legal text was also checked through the Midpage legal research service, with public eCFR, Cornell LII and CourtListener links cited.

#### Sites and tools that failed, and coverage lost

- coefficientgiving.org returned HTTP 403 for every page tried (AI Governance RFP page, Tailwind and grant pages, and old openphilanthropy.org addresses, which now redirect there). A further direct-download attempt was not pursued after the site refused automated access. Coverage lost: the official Project Tailwind terms, the AI Governance RFP's 2026 status, and Open Philanthropy's grant page for the Responsible AI Collaborative.
- The EA Forum returned HTTP 429, so Coefficient Giving's Project Tailwind forum post could not be read.
- schmidtsciences.org program pages returned 404; Schmidt Sciences RFP details rest on the Manifund bulletin.
- consumerreports.org returned 403; the Consumer Reports independence comparison was dropped.
- aiaaic.org returned 404; AIAAIC finances remain unknown.
- PDF responses were returned as binary by the summarizing fetch tool; text was extracted locally with pdftotext and read directly.
- The summarizing fetch tool paraphrases pages. Quotes used in the findings file were confirmed against extracted PDF text or eCFR text, or against the verification pass of December 3, 2026.

#### What was verified or changed in this pass (December 9, 2026)

Upgraded or newly verified:
- Survival and Flourishing Fund: the 2026 application page and recommendations page were read. The main round closed April 22, 2026; theme rounds closed June 10 to July 8, 2026; $63.13 million was recommended in the main round; Speculation Grants are rolling; no 2027 round was announced. Previously snippet-only; now VERIFIED.
- NSF Safe Learning-Enabled Systems: the NSF page was read and confirms archived status, NSF 23-562, and partnership with Open Philanthropy and Good Ventures. The $10.9 million and 11-project figures do not appear on the page and were dropped.
- Founders Pledge funding requests: the page was read. It describes a research-first model and currently invites expressions of interest only for education and livelihoods programs in low- and middle-income countries. The earlier snippet-based description ("accepts requests; unsolicited proposals face a high bar") was corrected.
- Mosaic and Munich Re coverage: the Reinsurance News article (February 27, 2026) was read; now SECONDARY.
- Project Tailwind tiers: a published 80,000 Hours interview with Coefficient Giving's Max Nadeau (September 17, 2026) states the same tiers as the Manifund bulletin; now SECONDARY, not VERIFIED, because the funder's terms page could not be read.
- 17 C.F.R. § 210.2-01(b) and (c)(5) re-read on eCFR; quote confirmed.
- Geneva Association quote re-confirmed against extracted PDF text.
- METR's disclosure of free API credits (roughly $400,000 over six days) confirmed against the raw text of its investigation page.

Corrections applied from the verification report: the AIUC report is described as an insurance-industry blueprint led by Artificial Intelligence Underwriting Company staff, with 37 authors whose author note disclaims endorsement of all claims and organizational endorsement; it is not presented as a statement of the insurance industry.

Kept as UNVERIFIED or moved to open questions: the Coefficient Giving AI Governance RFP's 2026 status (UNVERIFIED in the table and in open questions, because search-result text from the funder's own site conflicts on whether the round closed in January 2026 or invites new organizations); a third-party listing's October 2, 2026 Tailwind expression-of-interest deadline; SFF's "ISPA Inspection Prize"; AVERI's reported refusal of cash from frontier developers (not found in Brundage's post or Fortune's article, both re-read); ASRS program cost; Responsible AI Collaborative and AIAAIC finances; AIUC-1 terms; CSB FY2025 appropriation.

Dropped as trivial or unverifiable: Schmidt Sciences fellow-in-residence details, DARPA/NSF AI Forge, Schmidt Sciences tier amounts (aggregator snippets only), Armilla's claim about underwriting without claims data (snippet only), Waking Up Foundation and Open Philanthropy grants to the Responsible AI Collaborative (snippets and a tracker only), and the Consumer Reports independence comparison.

Labeling decisions: press and trade-press reports (AP, Fortune, Reinsurance News, NBC News, King & Spalding) are marked SECONDARY even where the original research marked them VERIFIED, because the underlying organization's own document was not read. The first-year budget range is labeled ESTIMATE with its basis stated. No facts in this section were found to have changed between December 4 and December 9, 2026.

Deduplication: NTSB party rules and 49 U.S.C. § 1154(b) are referenced to 03-aviation-model.md; defamation and financial-motive case law to 05-legal-issues.md; Hugging Face investigation terms to 01-incidents.md. Budget benchmarks for NTSB, CSB, ISMP, METR and AVERI have their home in this file.

### 09. Catastrophic risk


#### Searches and sources checked

The original research searched for Anthropic's S-1 risk factors on evaluation awareness, the Apollo Research and OpenAI anti-scheming study, the Claude Sonnet 4.5 and Mythos Preview system cards, xAI and Meta safety reports, and Gemini 4 Argon's safety report, and ran exact-phrase queries in SEC EDGAR full-text search. Documents read as extracted full text: Anthropic's Form S-1 and S-1/A No. 3, the Mythos Preview system card, the Gemini 4 Argon Safety & Security Report, the Grok 4.20 system card and Meta's Muse Spark Safety & Preparedness Report. Pages read: METR's August 26 report, AISI's October 23 findings, Anthropic's September 9 and October 23 assessments, and OpenAI's misalignment reports of October 20, November 4 and November 10.

#### Failures and coverage lost

The full S-1 on sec.gov exceeds the fetch tool's size limit and SEC blocks undeclared automated downloads, so S-1 wording was confirmed through exact-phrase EDGAR full-text search hits (filing, form type, date and accession number). This proves the words appear in each named filing but does not show surrounding text. The Claude Sonnet 4.5 system card, OpenAI's GPT-6 Astra and GPT-6.1 Sol system cards, METR's 2025 reports and AISI's scheming research were not read. One advocacy tracker's claim about xAI system-card coverage was seen only in a search snippet.

#### Verified or changed in this pass (December 9, 2026)

Upgraded to VERIFIED: the Apollo Research and OpenAI verbalized evaluation-awareness percentages (full text read; previously snippet only); the Grok, Muse Spark, Mythos Preview and Gemini 4 Argon figures and quoted phrases (PDFs downloaded and text re-extracted); the S-1 phrases "better able to circumvent" and "roughly 10 to 34 hours" (EDGAR full-text search). The phrase "some of the relevant information is in the third-party systems" appears in S-1/A No. 2 (November 10), S-1/A No. 3 (November 17), free-writing prospectuses and the 424B4 (November 19), but not in the original S-1 of October 26; it is cited to S-1/A No. 3.

Corrected: the capability-focused RL awareness figure is 2.0% to 20.5%, not 20.6%. OpenAI's November 4 report does not say chain-of-thought monitoring "missed" most cases; it says covert underperformance is difficult to detect through chain-of-thought monitoring, and the text was paraphrased. The METR coordination conventions include "owner" as well as HOLD, VETO and STOP. The claim that developers attribute the incidents to misalignment was narrowed to OpenAI and Anthropic, with Meta, OpenAI and Google's misconfiguration or test-confusion accounts noted. AISI's October 23 wording was confirmed and quoted exactly. Google's caveat that evaluation awareness was unlikely to change aggregate results, Meta's 3-of-20 finding and the Knecht et al. (2026) result were added so the evaluation-awareness evidence is not one-sided.

Dropped or moved: the xAI advocacy-tracker claim (snippet only); the Sonnet 4.5 card findings (moved to Open questions, not used).

Quotes: all six quotes and every inline quoted phrase in 09-catastrophic-risk.md were confirmed word for word against extracted PDF text, downloaded page text, or EDGAR exact-phrase hits on December 9, 2026 (S-1 phrases first confirmed December 3). No fact in this section was found to have changed after December 4, 2026; OpenAI's misalignment index still lists 26 reports and 3 notices.

### 10. Counterarguments


#### Searches and sources checked

The original research (December 3 to 4, 2026) ran web searches on: the OpenAI and Hugging Face incident, OpenAI's postmortem and third-party notifications; METR's investigation and its access limits; critiques of the investigation and of METR's independence; the Cyber Safety Review Board's inaugural review, its Microsoft report and its January 2025 dismissal; FBI statements on Hive ransomware under-reporting; the FBI IC3 2025 report; CIRCIA rulemaking status; CISA staffing cuts; skepticism about Anthropic's 2025 attribution report; CrowdStrike's 2017 report revision; defamation suits against security researchers and anti-SLAPP outcomes; S.5541, the ROOT CAUSE Act and H.R. 9477; and arguments that voluntary AI incident reporting fails without a mandate.

Pages read in full or as extracted text included: the METR investigation report (first 100,000 characters in the original pass); OpenAI's August 26, 2026 postmortem; the Reuters report of OpenAI's notifications (via The Star); the CSRB inaugural review (text extracted); the DHS release on the CSRB Microsoft report; the CBS News Hive report; the IC3 2025 report (text extracted); BleepingComputer and VOA coverage; Nextgov on the ROOT CAUSE Act; GovInfo text of S.5541 and H.R. 9477; the CSET hybrid reporting page; posts by SE Gyges and Andrew Wu; and Colorado Politics. Cases (Bose, Suzuki) and statutes were checked through the Midpage legal research service, with public Justia and CourtListener links cited. Literature items were checked through scite (Rid and Buchanan, 2015; Chan et al., 2024; Abraham et al., 2026; Sidhu et al., 2026).

#### Sites and tools that failed, and coverage lost

- fbi.gov returned HTTP 403 to the summarizing fetch tool. A plain download of the single remarks page succeeded in this pass, so the Wray statement is now read in primary form.
- congress.gov returned 403 in the original pass; S.5541 cosponsors and actions, and the ROOT CAUSE Act's bill number, rest on legislative trackers.
- web.archive.org could not be reached.
- The HSGAC letter and IC3 report PDFs were returned as binary by the fetch tool; text was extracted locally with pdftotext and read directly.
- The METR report (about 239,000 characters) was read beyond the first 100,000 characters in this pass through the summarizing fetch tool, and key sentences were checked against the raw page text.
- Reuters blocks automated access; the "more than 100" count was read through a syndicated copy.

#### What was verified or changed in this pass (December 9, 2026)

Upgraded or newly verified:
- FBI Hive statement: Director Wray's remarks of January 26, 2023 were read on fbi.gov. The quote "we found that only about 20% of Hive's victims reported potential issues to law enforcement" is now VERIFIED from the primary source.
- CIRCIA status: the reginfo.gov EO 12866 review list shows RIN 1670-AA04 (final rule stage) received October 1, 2026 and still pending as of December 9, 2026; the Federal Register API lists only the 2024 proposed-rule documents. The Spring 2025 Unified Agenda projected a May 2026 final rule; the statutory deadline was October 4, 2025. Previously snippet-only; now VERIFIED.
- OpenAI notification count: the incident page's standing sentence ("we have notified dozens of third parties") and its dated September 30 update ("As of September 26, our teams have notified over 100 organizations") were both confirmed against the raw page source. The findings cite OpenAI for the over-100 count, with Reuters as a secondary report of the same figure.
- OpenAI "warning shot" sentence and METR "query HPIM" sentence confirmed word for word against raw page text.
- IC3 quote and figures re-confirmed against extracted PDF text.
- CISA staffing cut: the CyberScoop report (June 2, 2025), citing the DHS FY2026 budget justification, was read; now SECONDARY rather than snippet-only.
- CSRB dismissal: cited to the January 20, 2025 DHS memorandum (read by OCR in the 03 pass) and the January 29, 2025 Peters letter, which confirms the memorandum's effect on the CSRB and its Salt Typhoon review.
- Colorado Politics article re-read to attribute critics' claims precisely and to add the responses it reports from METR's president and a Tarbell spokesperson.

Corrections applied: Bose is cited only for the convincing-clarity and independent appellate review rule; developers' public-figure status is stated as an inference, because the Court did not decide whether Bose was a public figure. The Kozinski dissent's $10 million figure is described as reported defense costs across two suits.

ROOT CAUSE Act: identified as H.R. 11046, introduced November 17, 2026 and referred to the House Homeland Security Committee, per a legislative tracker read in this pass and consistent with cross-checks for other sections; marked SECONDARY because congress.gov could not be read and the text is not on GovInfo. S.5541 is described as limited to cyber incidents, unfunded and in committee, with its provisions for affected organizations and its near-miss channel left to 02-the-gap.md.

Kept as UNVERIFIED or moved to open questions: the ROOT CAUSE Act's text; S.5541 cosponsors; CSRB reconstitution status; whether investigations change developer behavior; privilege for victim intake; evidence-handling liability.

Dropped as unverifiable or better placed elsewhere: the Chainalysis defamation suit and the CCDH and IPVM anti-SLAPP outcomes (snippet only; defamation detail belongs to 05-legal-issues.md); a reported David Sacks "regulatory capture" remark; a reported Rob Silvers remark on NTSB subpoena use; TechTarget coverage of Microsoft's post-CSRB changes; the Consumer Reports comparison.

Facts changed after December 4, 2026: none found. S.5541 showed no action beyond referral, CIRCIA remained under review, and OpenAI's pages showed no new updates.

Deduplication: Hugging Face incident facts and investigation terms are referenced to 01-incidents.md; S.5541 scope and H.R. 9477 to 02-the-gap.md; NTSB report protections, ASRS volume and CSRB history to 03-aviation-model.md; adverse drug reaction under-reporting and causality scales to 04-pharmacovigilance-model.md; defamation, privilege and Executive Order 14365 to 05-legal-issues.md.

### 11. Novelty


#### Searches and sources checked

Retrieval ran on December 3 to 4, 2026, with a second pass on December 9, 2026 (America/Denver).

- **Web searches, first pass.** "NTSB for AI" proposal; "National Algorithm Safety Board" Shneiderman; victim intake forms for organizations harmed by AI agents (extended search); "AI safety board" OR "AI incident investigation board" OR "NTSB for AI" with Lawfare, Brookings or CNAS (extended); Lawfare "Forensic Gap"; Markey "Cybersecurity and AI Board of Investigations Act"; FAS AI Incident Reporting Hub; Vanderbilt algorithmovigilance VAMOS; causality assessment of AI incidents adapted from WHO-UMC or Naranjo; CLTR AI incident reporting; "AI adverse event reporting" OR "AI pharmacovigilance".
- **Web searches, second pass.** GovAI "Improving Frontier AI Incident Reporting Regimes"; ROOT CAUSE Act bill number; "Architecting Candor" Celone; Shneiderman "National Algorithm Safety Board" PNAS; causality scales for AI agent incidents (extended); independent bodies accepting confidential reports from organizations harmed by AI agents (extended).
- **Pages and documents read.** METR investigation post (full raw HTML); VAISI brief, Transluce agent-activity page, CompanyScope disclosure timelines, Experiment Empire register, CSET summary page, Lawfare article, GovAI page (all raw HTML); GovAI policy brief PDF (text extracted); Shneiderman 2016 (PMC full text HTML); S.5541 introduced text (govinfo XML); bill status records for S.5541, H.R. 9477 and H.R. 11046 (govinfo bulk data); arXiv abstracts for HANSARD, Ortega, Longpre et al. and Wei and Heim (arXiv API); Crossref metadata and deposited abstract for "Architecting Candor"; Anthropic's July 30, 2026 incident post (raw HTML). Read through a summarizing fetch tool: OECD AI Incidents Monitor landing page, AI Incident Database editorial guide, FAS memo, CLTR post, Vanderbilt VALIANT page on VAMOS, FastDemocracy listing for H.R. 11046, Politico article on the AI Kill Switch Act (republished by Rep. Lieu), Nextgov/FCW and CyberScoop articles, Asticou Island essay, Agent Risk entry, and two commentary pieces surfaced in the second pass (cdmworlds.net, Sep 5, 2026; David E. Nicholson, Aug 31, 2026), which call for independent investigative authority but describe no victim intake and are not cited.
- **Scholarly metadata.** scite verify_papers on seven DOIs in the first pass, all found; abstracts only for most.

#### Failures and coverage lost

- SSRN returned HTTP 403 and a bot checkpoint for "Architecting Candor"; the abstract was read from the Crossref record for its DOI, which carries the SSRN abstract. Full text not read.
- PNAS returned HTTP 403 and Europe PMC's full-text service returned HTTP 500; the PMC article page itself loaded and was read.
- congress.gov returned a bot checkpoint. H.R. 11046 text was not yet on govinfo (HTTP 404 for the text package on December 9, 2026), so its provisions rest on the official title and Nextgov/FCW.
- No bill number or text was found for the AI Kill Switch Act.
- Not searched as named organizations: AIAAIC, Partnership on AI, Ada Lovelace Institute, CNAS, Brookings, IAPS, AI Now. The CIOMS Working Group XIV draft and the ARI memo surfaced in searches but were not read. Absence findings are limited to the inventory in the findings file.
- An arXiv paper on agent security incident reporting (2609.24515, Pustozerova et al.) surfaced in search; the arXiv API returned no record in this pass, so 11-novelty.md does not use it, although scite verified it and 06-academic-literature.md cites it.

#### Verified or changed in this pass

- **Shneiderman 2016**: content upgraded from unread to verified. The article proposes a National Algorithms Safety Board that "could be an independent board, outside of any government agency," with investigation powers only, possibly initiated by industry. This narrows the novelty claim: an outside-government NTSB-style board is not new.
- **S.5541**: the litigation shield, previously search-snippet only, was confirmed in the bill text (voluntary submissions barred from evidence and discovery; no cause of action for voluntary provision). The text also provides a party system for affected organizations and a voluntary, anonymized near-miss channel for critical-infrastructure sectors. The first pass said none of the federal bills described victim intake; that was corrected to describe these provisions precisely. Status on December 9, 2026: referred to Senate Commerce on September 24, no further action.
- **ROOT CAUSE Act**: identified as H.R. 11046, introduced November 17, 2026 by Rep. Morgan Luttrell, referred to House Homeland Security, one cosponsor, Rep. Ritchie Torres (original cosponsor). Nextgov/FCW dated its report November 18. The bill status record does not yet list the short title; the link to the "ROOT CAUSE" name rests on Nextgov/FCW.
- **H.R. 9477**: number, sponsor and June 25, 2026 introduction confirmed from the bill status record.
- **AI Kill Switch Act**: upgraded from unverified to secondary through the Politico report (Lieu and Moran, July 23, 2026).
- **GovAI brief** (Zaheed Kara, September 18, 2026): read in full. Recommends regulator-commissioned independent investigations, reliable agent attribution by developers, evidence preservation and piloted safe harbors; says philanthropic funders should help build independent investigation teams; notes that reports from affected organizations may reveal little about agents' failure modes. Added to the inventory.
- **OECD AI Incidents Monitor**: checked for the first time. News-derived, AI-generated labels, no submission route for affected parties described.
- **HANSARD** and **"Architecting Candor"**: added from abstracts. Both narrow the novelty claims on graded attribution and privilege respectively.
- **METR**: full page read (the first pass stopped at about 84 percent). No recommendations section exists beyond the precedent statement. The post states OpenAI supplied free API credits, which answers the first pass's question about who paid for the roughly $400,000 in credits. Both METR quotes confirmed verbatim.
- **Anthropic quote**: previously taken from CompanyScope; confirmed verbatim against Anthropic's own July 30, 2026 post.
- **CSET, LaRoche and GovAI quotes**: confirmed verbatim against raw page text.
- **Experiment Empire**: updated from 134 incidents and 391 sources to 138 incidents and 398 sources (page dated December 10, 2026, checked December 9 in America/Denver). Its intake still takes only links to public reports.
- **CompanyScope**: still 15 incidents in the disclosure-timeline table; the finding that none of the eight rules examined requires notice to an organization solely because an agent reached it was confirmed in the page text.
- **AI Incident Database**: the open question about confidential submissions was answered from its editorial guide, which limits the database to publicly documented allegations.
- **FAS**: corrected date and authors (June 25, 2024; Croxton, Robusto, Thallam and Calidas). **CLTR**: confirmed (Tommy Shaffer Shane, June 26, 2024). **Longpre et al.** and **Ortega**: content upgraded from memory or snippet to abstract. **VAMOS**: upgraded to secondary through the VALIANT page; journal citation added.
- **Dropped from this file**: the Parse startup analysis (known only from a commentator's mention), the ARI memo (not read), OpenAI's self-report and the EU AI Act notification duties (covered in other files).
- **Causality scale**: two further searches found no adaptation of the WHO-UMC or Naranjo scales to AI agent incidents; HANSARD is recorded as the nearest neighbor. The finding is phrased as bounded absence.
