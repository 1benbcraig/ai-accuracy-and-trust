# How existing legal and medical AI tools compare with XSearch (2026-11-06)

This is Claude's research from vendor pages, library guides and reviews. Claude has not used any of these tools. Finding no feature is not proof that it doesn't exist.

## What the tools do
- **CoCounsel (Thomson Reuters / Westlaw):** writes "a summarized response with link to trusted Practical Law and Westlaw content." The page describes no feature that flags unsupported statements. [TR blog](https://legal.thomsonreuters.com/blog/legal-ai-tools-essential-for-attorneys/)
- **Lexis+ AI / Protégé:** each response comes with "linked citations." Source Link "pinpoints the specific passage that grounds the AI's response," one click away (Sept 30, 2025). Checking falls to the user: "Verify that the quoted or summarised proposition appears in the source." [Source Link](https://www.lexisnexis.com/community/amp-insights/81/3-ways-the-new-source-link-feature-in-lexisnexis-protege-builds-trust-in-legal-ai) · [LexisNexis UK guide](https://www.lexisnexis.co.uk/insights/product-feature-fact-checking-ai-how-to-verify-ai-generated-legal-content-with-citations/index.html)
- **GC AI:** clicking a citation opens the source "with the exact text highlighted." Its docs say "Always verify citations when accuracy is critical." [GC AI docs](https://docs.gc.ai/docs/knowledge-bases/citations)
- **Harvey:** gives cited answers; "the lawyer remains responsible for deciding whether it supports the conclusion" (a competitor's review). [GC AI review of Harvey](https://gc.ai/blog/harvey-legal-ai-review)
- **UpToDate Expert AI (Wolters Kluwer, Sept 2025):** draws "solely from Wolters Kluwer evidence-based content." Users get one-click access to "the source of the answer in UpToDate, and the step-by-step rationale." A library guide advises: "Always think critically & verify independently." [Wolters Kluwer](https://www.wolterskluwer.com/en/news/uptodate-expert-ai-genai-clinical-decision-support) · [URMC guide](https://libguides.urmc.rochester.edu/c.php?g=1459840&p=10895989)
- **OpenEvidence:** "a written answer with numbered citations." Its only controls are two modes, Quick Consult and Deep Consult. EvidenceGrade rates how strong the evidence is; it doesn't flag unsupported claims. Its official guide page failed to load, so this comes from a third-party explainer. [Clinical AI Report](https://clinicalaireport.com/what-is-openevidence)
- **Earlier finding (Stanford, 2024):** the legal research tools still hallucinated 17% to 33% of the time. [Magesh et al.](https://arxiv.org/abs/2405.20362)

## How XSearch differs (holds up as far as checked)
1. **Order.** These tools show the AI's answer first, with sources a click away. XSearch shows the exact source passages first, and they stay on screen.
2. **Control over rewriting.** No tool found lets the user choose how much the answer is rewritten, or turn rewriting off. The closest are answer modes and follow-up prompts.
3. **Automatic check.** No tool found automatically compares each sentence with its source and flags drift. Each one leaves that check to the user.

## Where the tools already match XSearch
- A curated, single source collection (UpToDate, Westlaw, Lexis).
- Citations tied to an exact passage, one click away (Lexis Source Link, GC AI).
