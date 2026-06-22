# TakeMeter

A four-class text classifier for r/soccer posts and comments. Fine-tunes DistilBERT on 225 hand-labeled examples to distinguish: **analysis**, **hot_take**, **reaction**, and **news**.

**Demo video:** [Watch on Loom](https://www.loom.com/share/a89adee207454e56a7d7d1331fdc8eef)

---

### Community: r/soccer

**r/soccer** is a large English-language Reddit community (15M+ members) covering global football.

**Why this community:** A single triggering event such as a transfer, a match result, a VAR decision, produces all four label types simultaneously in the same thread: news links, emotional reactions, argued takes with stats, and ungrounded hot takes. This natural co-occurrence means 200 labeled examples drawn from a handful of threads will contain genuine label diversity without having to hunt for it.

**Labels:**

| Label | Definition |
|---|---|
| **analysis** | Structured argument backed by specific, verifiable evidence (statistics, tactical observations, historical comparisons). The claim depends on the evidence -- it would collapse without it. |
| **hot_take** | Bold, confident assertion stated without supporting evidence. Declares rather than argues. Evidence, if present, is decorative rather than load-bearing. |
| **reaction** | Immediate emotional response to a specific recent event (a goal, result, red card, transfer news). Feeling-first, little to no argument. Requires an identifiable triggering event. |
| **news** | Shares external content (a clip, match result, official announcement, journalist report) without adding a personal argument. The title acts as a neutral headline. |

**Examples:**

| Label | Example 1 | Example 2 |
|---|---|---|
| **analysis** | "La Liga has produced the last 4 Ballon d'Or winners. The 'Premier League is the best league' argument falls apart when you look at player development outcomes over a decade." | "He's not underrated. He's rated exactly how he should be rated -- everyone is very thankful for one of the best individual performances at an international tournament, but his club performances don't justify more." |
| **hot_take** | "Mbappe will never win a World Cup. It's just not happening. Move on." | "Al Hilal paying 100M euro for him and paying him 100M euro salary a season is the worst deal in football history by far. He almost doesnt play but they are worst when he plays." |
| **reaction** | "I genuinely can't support this team anymore after that performance. Pathetic." | "Holy sh*t Japan topping a group with Germany and Spain is insane" |
| **news** | "Lewandowski now above Benzema on all-time UCL scorers list" (linking to stat graphic) | "BREAKING: Manchester City banned from Champions League for two seasons by UEFA and fined 30 million euros" |

---

## Dataset

**Source:** 225 r/soccer posts and comments collected from Reddit. Posts were used mainly for the news class; comments supplied analysis, hot_take, and reaction examples.

**Labeling process:** Each example was first pre-labeled by Groq's `llama-3.3-70b-versatile` using the four label definitions and one clear example per label. Every prediction was then reviewed manually; examples where the model's label differed from human judgment were flagged and reconsidered first, as disagreements concentrated the hard cases. The final `label` column reflects the human decision throughout. Groq agreed with the human on approximately 72% of examples.

**Distribution:**

| Label | Count | Share |
|---|---|---|
| news | 68 | 30% |
| reaction | 62 | 28% |
| hot_take | 59 | 26% |
| analysis | 36 | 16% |
| **Total** | **225** | |

The full dataset is in `data/takemeter_dataset.csv` with columns `text`, `label`, `notes`, `source_id`, and `score`. The `notes` column documents 38 borderline cases where two labels were plausible; those decisions are explained in `planning.md`.

**Difficult-to-label examples:**

**1. "That squad finishes about 14th these days. De Bruyne doing a lot of the carrying."**
Candidates: analysis or hot_take. Both claims are specific and verifiable in principle, which pulls toward analysis. But neither is backed by explicit evidence in the text (no stats, no source, no cited comparison). Decision rule: evidence must be explicitly present in the text, not merely implied. Labeled **analysis** because the claims are grounded assertions about observable facts, not decorative decoration on a prior conclusion. The fine-tuned model later called this hot_take, and the model's read is defensible. This case reveals that the definition's "load-bearing vs. decorative" distinction is harder to apply when evidence is implicit.

**2. "Al Hilal paying 100M euro for him and paying him 100M euro salary a season is the worst deal in football history by far. He almost doesnt play but they are worst when he plays."**
Candidates: analysis or hot_take. The post contains specific figures (contract values) and a performance claim, which superficially resembles analysis. Decision rule: the figures are cited without a source, the conclusion ("worst deal in football history") is maximalist and unverifiable, and the performance claim is asserted rather than demonstrated. Evidence present in the text is decorative. The claim would be stated just as confidently without the numbers. Labeled **hot_take**.

**3. "Am I the only one who thinks the new kit is terrible? Looks cheap compared to last season."**
Candidates: reaction or hot_take. The phrasing sounds emotional. Decision rule: reaction requires an identifiable triggering event the post is responding to in the moment. This post has no event anchor -- no match, no announcement, no specific moment. "Am I the only one who thinks..." is soliciting validation of an opinion, not expressing a time-stamped feeling. Labeled **hot_take**.

---

## Models

### Baseline: Groq zero-shot (llama-3.3-70b-versatile)

Classified each test example using a system prompt containing all four label definitions and one clear example post per label. No training data was seen by the model. Results were collected by passing each test example as the user message and recording the model's single-word label response.

**System prompt:**

```
You are classifying posts and comments from r/soccer, a global football community on Reddit.
Assign each post to exactly one of the following categories.

analysis: A post that makes a structured argument backed by specific, verifiable evidence such as statistics, comparisons, observations, or match data. The claim would still stand if you removed the opinion framing.
Example: "La Liga has produced the last 4 Ballon d'Or winners. The 'Premier League is the best league' argument falls apart when you look at player development outcomes over a decade."

hot_take: A bold, confident opinion stated without supporting evidence. The post asserts rather than argues. The claim might be correct, but the reasoning is not given.
Example: "Mbappe will never win a World Cup. It's just not happening. Move on."

reaction: An immediate emotional response to a specific recent event. The post expresses a feeling in the moment. Little to no argument; the purpose is to share an emotional state, not to make a case.
Example: "I genuinely can't support this team anymore after that performance. Pathetic."

news: A post whose primary function is sharing a piece of external content such as a goal clip, a stat graphic, a journalist quote, an official transfer announcement, or a match result, without any personal argument added. The title acts as a neutral headline.
Example: "Lewandowski now above Benzema on all-time UCL scorers list"

Respond with ONLY the label name. Do not explain your reasoning. Do not add punctuation.

Valid labels:
analysis
hot_take
reaction
news
```

### Fine-tuned: DistilBERT

`distilbert-base-uncased` with a 4-class classification head, fine-tuned on the 70% training split using Google Colab.

**Hyperparameter changes from defaults:**

| Parameter | Default | Used | Why |
|---|---|---|---|
| `warmup_steps` | 50 | 10 | Critical fix. With ~157 training examples and batch size 16, there are only ~60 total training steps across 8 epochs. Warmup of 50 kept the learning rate ramping up for most of training, preventing the model from ever reaching its target rate. 10 warmup steps is appropriate for this dataset size. |
| `num_train_epochs` | 3 | 8 | Loss was still falling at epoch 3. Extended to 8; val accuracy plateaued at 76.5% after epoch 2, and `load_best_model_at_end=True` restores the epoch-3 checkpoint (lowest val loss 0.670) for test evaluation. |
| `learning_rate` | 2e-5 | 3e-5 | A slightly higher rate to help on a small dataset where the analysis class has only ~25 training examples after the split. |

**Training curve:**

| Epoch | Train Loss | Val Loss | Val Accuracy |
|---|---|---|---|
| 1 | 0.657 | 0.816 | 73.5% |
| 2 | 0.495 | 0.725 | 76.5% |
| 3 | 0.342 | 0.680 | 76.5% |
| 4 | 0.233 | 0.677 | 76.5% |
| 5 | 0.165 | 0.670 | 76.5% |
| 6 | 0.111 | 0.675 | 76.5% |
| 7 | 0.089 | 0.690 | 76.5% |
| 8 | 0.076 | 0.693 | 76.5% |

---

## Evaluation Results

Test set: 34 examples (15% stratified holdout, handled by the notebook).

### Overall

| Metric | Baseline (Groq zero-shot) | Fine-tuned DistilBERT |
|---|---|---|
| Accuracy | **0.706** | 0.676 |
| Macro F1 | 0.63 | **0.68** |

Overall accuracy dropped slightly (-0.03) while macro F1 improved (+0.05). Macro F1 is the correct primary metric here: class sizes are unequal, and a model that predicts the majority class for everything would score well on accuracy while being useless. The improvement in macro F1 is driven almost entirely by the analysis class.

### Per-Class Metrics

| Label | Support | Baseline P | Baseline R | Baseline F1 | Fine-tuned P | Fine-tuned R | Fine-tuned F1 | Change |
|---|---|---|---|---|---|---|---|---|
| news | 10 | 0.91 | 1.00 | 0.95 | 0.90 | 0.90 | 0.90 | -0.05 |
| reaction | 10 | 0.64 | 0.70 | 0.67 | 0.71 | 0.50 | 0.59 | -0.08 |
| analysis | 5 | 0.50 | 0.20 | 0.29 | 0.75 | 0.60 | **0.67** | **+0.38** |
| hot_take | 9 | 0.60 | 0.67 | 0.63 | 0.46 | 0.67 | 0.55 | -0.08 |

The headline result: analysis F1 went from 0.29 to 0.67, raising recall from 0.20 to 0.60. The baseline was nearly missing the hardest and rarest class entirely. Fine-tuning fixed that at a cost: the model now over-predicts hot_take (precision 0.46), pulling in errors from both reaction and analysis.

### Confusion Matrix (Fine-Tuned Model)

|  | Pred: news | Pred: reaction | Pred: analysis | Pred: hot_take |
|---|---|---|---|---|
| **True: news** | **9** | 1 | 0 | 0 |
| **True: reaction** | 0 | **5** | 0 | 5 |
| **True: analysis** | 0 | 0 | **3** | 2 |
| **True: hot_take** | 1 | 1 | 1 | **6** |

The dominant error pattern is **reaction misclassified as hot_take** (5 of 10 reaction examples). The second pattern is **analysis misclassified as hot_take** (2 of 5).

---

## Error Analysis

11 of 34 test examples were wrong. Before writing this analysis, all 11 misclassified examples were pasted into Claude with a prompt asking it to identify common patterns across the errors. It surfaced three: 
- (1) reaction examples where the triggering event is not mentioned in the comment text itself
- (2) short low-information posts where there is little text signal to classify
- (3) sarcasm and irony being read as a factually different label. 

All three were verified manually against the 11 examples. Pattern 1 holds in 5 of 11 cases. Pattern 2 largely overlaps with Pattern 1. Pattern 3 holds clearly in one case.

**Dominant pattern: reaction absorbed into hot_take (5 of 11 errors)**

The single largest failure. Five reaction examples were called hot_take:

- *"I want to laugh, but I'm in no position to."* (confidence 0.41)
- *"The absolute panic of the Ipswich players whenever they get the ball is quite sad"* (confidence 0.39)
- *"Now he has more points than Arsenal this season"* (confidence 0.46)
- *"Frimpong looks 99% done and Kirkez is looking likely..."* (confidence 0.41)
- *"You make so many negative comments about Arsenal on every thread."* (confidence 0.41)

All five are short, assertive statements with no mention of the specific event they are responding to. The classifier only sees the comment text. Stripped of that context, these read as bold declarations (hot_take) rather than event-triggered feelings (reaction). All five have confidence below 0.46, showing the model was not making confident wrong calls but genuinely uncertain.

This is a structural data problem, not a definition problem: reaction is an inherently context-dependent label. The triggering event that makes something a reaction rather than a hot_take almost never appears in the comment itself. The fix is not more examples of the same type, it is including the parent post title or thread context as a second input field.

**Deep analysis -- Error 1:**

> "That squad finishes about 14th these days. De Bruyne doing a lot of the carrying."
> True: analysis | Predicted: hot_take | Confidence: 0.48

Labeled analysis because both claims are specific and verifiable. But the post cites no explicit evidence. In this case, both claims are stated as bare assertions with no stats, no source, and no comparison to back them up. The model's hot_take prediction is a reasonable read of the text. This is a boundary annotation problem: the analysis definition says "the claim would still stand if you removed the opinion framing," but this post has no visible evidence to remove in the first place. A stricter rule such as an evidence must be explicitly present in the text, would move this example to hot_take and produce a more learnable boundary.

**Deep analysis -- Error 2:**

> "Al Hilal paying 100M euro for him and paying him 100M euro salary a season is the worst deal in football history by far. He almost doesnt play but they are worst when he plays."
> True: hot_take | Predicted: analysis | Confidence: 0.50

The mirror image of Error 1. The model called this analysis because it contains specific figures and a performance claim. But the figures are cited without a source, the conclusion ("worst deal in football history") is maximalist and unverifiable, and the performance claim ("worst when he plays") is asserted rather than demonstrated. This is the clearest example of the predicted failure mode: the model is using "contains numbers" as a proxy for "is analysis" rather than asking whether the evidence is load-bearing. Fixing this would require training examples that explicitly show high-confidence numerical claims being labeled hot_take when the logic does not hold up.

**Deep analysis -- Error 3:**

> "Bale: I'll probably leave Madrid. Ronaldo: I might leave Madrid. Zidane: Right, I'm off."
> True: hot_take | Predicted: news | Confidence: 0.59

A sarcastic skit format combining three real quotes into an implied narrative about club chaos. The model predicted news with relatively high confidence probably because the text contains real names, reported statements, and references to real departures. Sarcasm is systematically hard for text classifiers: the surface content signals one label (factual reporting) while the intent signals another (a wry hot take). The training set has very few sarcasm examples, so the model never saw this form represented. This is a data coverage gap, not a definition flaw.

---

## Sample Classifications

Five examples from the test set:

| Text (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "BREAKING: Manchester City banned from Champions League for two seasons by UEFA and fined 30 million euros" | news | news | high |
| "Holy sh*t Japan topping a group with Germany and Spain is insane" | reaction | reaction | high |
| "He's not underrated. He's rated exactly how he should be rated -- everyone is very thankful for one of the best individual performances at an international tournament..." | analysis | analysis | moderate |
| "That squad finishes about 14th these days. De Bruyne doing a lot of the carrying." | analysis | hot_take | 0.48 |
| "I want to laugh, but I'm in no position to." | reaction | hot_take | 0.41 |

The first example illustrates the model's strongest case. "BREAKING: Manchester City banned from Champions League" has headline structure ("BREAKING"), an official verb ("banned"), an institutional actor (UEFA), and a precise penalty (30 million euros), all strong news signals that both models identify reliably.

---

## What the Model Captured vs. What Was Intended

The label definitions were written around **discourse function**: what is this post trying to do? The model learned **surface features**: what does this post look like?

For **news**, these aligned well. News posts have strong, consistent surface signals (headline syntax, external source names, score-line formats) so the model learned the right thing for the right reason.

For **analysis vs. hot_take**, the alignment was partial. The model learned that text with specific numbers and names tends to be analysis, which is sometimes correct. But it operationalized this as "contains numbers" rather than "contains load-bearing evidence the claim depends on." That is why the Al Hilal example was called analysis, and the De Bruyne example was called hot_take. The intended boundary is about logical structure; the learned boundary is about lexical content.

For **reaction**, the gap is largest. The definition requires an event anchor: a specific triggering moment the comment is responding to. That anchor almost never appears in the comment text itself; it lives in the parent post or the match thread. The model had no access to that context, so it learned whatever surface features weakly correlate with reaction (present-tense verb forms, exclamation patterns, player names in excited framing). When those features overlap with hot_take language, the model fails. The label as defined is not fully learnable from comment text alone without contextual input.

---

## Spec Reflection

**One way the spec helped:** The requirement to write explicit decision rules for edge cases before annotating forced a concrete answer to the hardest boundary: evidence is load-bearing if the claim depends on it, and decorative if the claim would be stated just as confidently without it. Having that rule written down before touching the data made annotation faster and more consistent.

**One way the implementation diverged:** The data collection plan described pulling posts via the Reddit community thread: candidate posts and comments were browsed and individually chosen for inclusion. Manual selection introduced judgment at the collection stage, not just at the labeling stage. Posts that were too ambiguous to even attempt a label were skipped before the annotation step, which may have made the dataset cleaner than a fully automated pull but also means the difficulty distribution reflects what a human found worth labeling rather than a true random sample.

---

## AI Usage

**1. Label stress-testing before annotation**

Before annotating any examples, Claude was asked to generate 10 posts sitting at the hardest label boundaries -- 5 between hot_take and analysis, 5 between news and hot_take -- using the four label definitions and decision rules from planning.md. Generated examples included stat-heavy assertions like "Rodri's passing accuracy drops 6 points in UCL knockout stages -- this is why City always fall short." This was used to test the load-bearing-vs-decorative rule before it mattered. The generated post was labeled hot_take because the stat was cherry-picked to support a pre-formed conclusion. No generated posts were added to the training dataset.

**2. Pre-annotation labeling with Groq**

Groq's `llama-3.3-70b-versatile` was used to pre-label all 225 examples before manual annotation, using the same system prompt later used as the zero-shot baseline. Every prediction was manually reviewed. Examples where the model's label differed from the human judgment were flagged with a note in the `notes` column explaining the disagreement and the final decision. The model agreed with the human on approximately 72% of examples; the 28% disagreements were the most useful annotation decisions to make, as they concentrated the hard cases. The final `label` column reflects the human decision throughout. This use of Groq for pre-labeling is disclosed in the dataset notes.