# Finding: is there research on AI accuracy by type of thinking? (10/20)

*Ben (10/20, voice): "verify that there is no existing research that we can find showing the accuracy of different types of thinking… If that's all true, then we can just avoid the whole issue of trying to show the usual accuracy per thinking because that data doesn't exist." Read 10/20 evening in the browser pane (full text, searched for exact passages) unless marked. Findings only, not decisions. To be pointed to from the sources doc and the guide at their next rewrite.*

## Short answer
Research that splits AI performance by kind of ability **does exist**, so "that data doesn't exist" is not quite right. But none found gives what 2S would need: how often a claim of a given type, in an everyday answer, from the model 2S uses (Claude Sonnet 5.5), turns out accurate. So showing "type X claims are usually N% accurate" on the page still has no published number behind it.

## What was found

**1. Fudan taxonomy — Fang, Wo, Jiang, Qin, Xiao, "From Isolated Tasks to Structured Capabilities: A Multilayer Taxonomy for Large Language Models," arXiv 2607.22182v1, July 24, 2026 (preprint). Read in full text.**
- 14 domains in three layers, verbatim from section 3: "The Primitive layer includes Perception, Attention, and Memory. The Constructed layer includes Language-Semantic Competence, Language-Pragmatic Competence, Reasoning, Emotion, and Theory of Mind. The Integrative layer includes Metacognition, Social Reasoning and Interaction, Planning and Decision-Making, Creativity and Innovation, Cultural Competence, and Moral Reasoning." 91 subskills in its appendix.
- It maps research papers (15,934), not model accuracy. No per-domain accuracy anywhere in the text (searched for accuracy/performance passages).
- Its own caveat (section 5.4): the domains and layers "should therefore be viewed as conceptual and diagnostic hypotheses, not as established properties of LLMs."
- It is built for sorting research, not for labeling single sentences in an answer; several domains (Perception, Attention, Emotion) rarely fit a factual claim.

**2. ADeLe — Zhou, Pacchiardi, Martínez-Plumed, … Hernández-Orallo, "General Scales Unlock AI Evaluation with Explanatory and Predictive Power," arXiv 2503.06378v2, March 2025 (preprint; Microsoft Research Asia, Universitat Politècnica de València, Cambridge and others). Read in parts of the full text.**
- Rates each test question by how much it demands of 18 dimensions on a 0–5 scale (an AI model, GPT-4o, does the rating), then gives each model an "ability profile."
- "Ability" is not accuracy: it is defined as "the demand level of those items for which there is a 0.5 chance of being correct."
- Dimensions include Attention and Scan; Verbal Comprehension; Verbal Expression; Conceptualisation, Learning and Abstraction; Identifying Relevant Information; Critical Thinking Processes; Calibrating Knowns and Unknowns; Mind Modelling and Social Cognition; Logical Reasoning; Quantitative Reasoning; Spatio-physical Reasoning; five Knowledge areas (applied, everyday, formal, natural and social sciences); plus Atypicality, Volume and Unguessability.
- 15 models from three families (OpenAI's Babbage-002 through GPT-4o and o1-mini, plus others including DeepSeek R1 distills). No Claude model. Test questions came from 63 benchmark tasks, not everyday chat answers.
- Finding relevant to the confidence idea: it can predict, question by question, whether a model will succeed, from the demand ratings.

**3. Inductive vs deductive reasoning — UCLA and Amazon study, reported by The Decoder (Sept 23, 2024). Read the news article only; the paper itself not yet read.**
- Per the article: GPT-4 reached near-perfect accuracy on inductive tasks (learning a rule from examples), and struggled more with deductive tasks (applying given rules), especially unusual ones like arithmetic in other number bases. Synthetic puzzle tasks, not everyday claims, and older models.
- The paper's title and arXiv number: unverified (likely "Inductive or Deductive? Rethinking the Fundamental Reasoning Abilities of LLMs," from Claude's memory — check before citing).

## What this means for 2S (Claude's reading, not decided)
- Ben's conclusion holds in practice: no published "usually N% accurate" figure exists for Claude's everyday claims by type. Showing one on the page would mean inventing it or borrowing numbers from other models and test sets.
- ADeLe may be a better source for the tag list than the Fudan taxonomy: it was designed for an AI to rate individual questions, its dimensions fit factual claims (knowledge areas, quantitative, logical reasoning), and it is tied to measured performance. Fudan's list was designed for sorting research papers.
- Not read yet: the Fudan paper's 91-subskill appendix in full; ADeLe's full rubrics (its section 9); the UCLA/Amazon paper; Burnell et al. 2026 (cited by the Fudan paper as a related cognitive framework).

## Links
- Fudan: https://arxiv.org/html/2607.22182
- ADeLe: https://arxiv.org/html/2503.06378v2 · Microsoft blog: https://www.microsoft.com/en-us/research/blog/adele-predicting-and-explaining-ai-performance-across-tasks
- The Decoder: https://the-decoder.com/ai-language-models-ace-inductive-reasoning-but-struggle-with-deductive-tasks-new-study-finds/
