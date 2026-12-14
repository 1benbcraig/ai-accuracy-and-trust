# Finding: ADeLe ability scores for current models, and how many honest tiers (10/22)

*Ben (10/22, voice): wants a relative strong-to-weak rating per ability, tied to accuracy, with as many levels as the data honestly supports; OK that it isn't Claude. Findings only; nothing built yet.*

## Source of the numbers
- ADeLe paper: Zhou et al., *Nature* (2026), https://www.nature.com/articles/s41586-026-10303-2 (preprint arXiv 2503.06378).
- Per-model ability scores (numbers behind the radar charts) published by the GPAI Policy Lab, "Tracking AI progress across 18 cognitive dimensions" (Aug 2026): https://github.com/General-Purpose-AI-Policy-Lab/adele-extension (commit 0745815, Aug 26, 2026). Files: `data/ability_profiles_MaxAuxDiff=0_DupThresh=100.csv` (the 15 Nature-paper models, "extracted from the ADeLe repository") and `data/additional_results_16June2026.csv` (6 newer models: Gemini 2.5 Flash, Gemini 3.1 Flash, Gemini 3.1 Pro, LLaMA 4, GPT-5.2-Chat, o3-mini). No Claude model. No license file in the repo: cite, don't republish the files.
- What a score means: the difficulty level (0–5+) at which the model gets about half the questions right; easier questions much more often, harder ones much less. Built from how often models answered test questions correctly, so it is tied to accuracy, but it is not a percent-correct figure.

## Method (Claude's)
- 7 recent/strongest models: o1, GPT-5.2-Chat, Gemini 3.1 Pro, Gemini 3.1 Flash, o3-mini, Gemini 2.5 Flash, LLaMA 4. For each model, each ability's score minus that model's average (so it's "relative strength"), then averaged across the 7.
- The 16 abilities 2S tags (ADeLe's 18 minus Atypicality, used as Likely familiarity, and Volume).

## Result: relative strength, average over 7 models (spread across models in brackets)
| Ability | Relative score | Between-model spread (SD) |
|---|---|---|
| Mind modelling & social cognition | +1.64 | 0.36 |
| Social sciences & humanities knowledge | +1.60 | 0.34 |
| Everyday knowledge | +0.85 | 0.35 |
| Spatial-physical reasoning | +0.33 | 0.72 (varies a lot) |
| Verbal comprehension | +0.16 | 0.42 |
| Identifying relevant information | +0.05 | 0.55 |
| Applied sciences knowledge | −0.01 | 0.32 |
| Conceptualisation & abstraction | −0.07 | 0.50 |
| Critical thinking | −0.30 | 0.30 |
| Formal sciences knowledge | −0.38 | 0.27 |
| Logical reasoning | −0.47 | 0.29 |
| Natural sciences knowledge | −0.49 | 0.35 |
| Verbal expression | −0.53 | 0.48 |
| Quantitative reasoning | −0.69 | 0.36 |
| Calibrating knowns & unknowns | −0.84 | 0.26 |
| Attention & scan | −0.85 | 0.86 (varies a lot) |

## How many levels (Claude's read)
- Total spread ≈ 2.5 points; the uncertainty of each 7-model average is roughly 0.1–0.3 points. That supports about 5 levels, roughly half a point each. More than 5 would claim precision the data doesn't have.
- Two abilities swing a lot between models (Attention & scan; Spatial-physical reasoning): their level is less reliable.
- Using all 21 models instead of the 7 recent ones moves a few middle abilities (e.g., Spatial-physical reasoning drops to slightly below average; Natural sciences rises to about average). The top three and the bottom group hold.
- Notable: "Calibrating knowns & unknowns," the ability 2S tags most often, is near the bottom for every recent model.

## Claude's proposed 5 levels (not agreed)
- Very strong: Mind modelling & social cognition; Social sciences & humanities knowledge
- Strong: Everyday knowledge
- Average: Spatial-physical reasoning*; Verbal comprehension; Identifying relevant information; Applied sciences knowledge; Conceptualisation & abstraction
- Weak: Critical thinking; Formal sciences knowledge; Logical reasoning; Natural sciences knowledge; Verbal expression; Quantitative reasoning
- Very weak: Calibrating knowns & unknowns; Attention & scan*
(* varies a lot between models). Cut points (Claude's): +1.25, +0.5, −0.25, −0.75.
