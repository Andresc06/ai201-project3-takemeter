# Project Planning — TakeMeter

## Community, Labels, and Taxonomy

---

### Community: r/soccer

**r/soccer** is a large English-language Reddit community (15M+ members) covering global football.

**Why this community:** A single triggering event such as a transfer, a match result, a VAR decision, produces all four label types simultaneously in the same thread: news links, emotional reactions, argued takes with stats, and ungrounded hot takes. This natural co-occurrence means 200 labeled examples drawn from a handful of threads will contain genuine label diversity without having to hunt for it.

---

### Label Taxonomy

#### Analysis
A post that makes a structured argument backed by specific, verifiable evidence such as statistics, comparisons, observations, or match data. The claim would still stand if we removed the opinion framing.

**Clear example:**
> "La Liga has produced the last 4 Ballon d'Or winners. The 'Premier League is the best league' argument falls apart when you look at player development outcomes over a decade."

---

#### Hot_take
A bold, confident opinion stated without supporting evidence. The post asserts rather than argues. The claim might be correct, but the reasoning is not given.

**Clear example:**
> "Mbappe will never win a World Cup. It's just not happening. Move on."

---

#### Reaction
An immediate emotional response to a specific recent event. The post expresses a feeling in the moment. Little to no argument; the purpose is to share an emotional state, not to make a case.

**Clear example:**
> "I genuinely can't support this team anymore after that performance. Pathetic."

---

#### News
A post whose primary function is sharing a piece of external content such as a goal clip, a stat graphic, a journalist's quote, an official transfer announcement, or a match result, without any personal argument added. The title acts as a neutral headline.

**Clear example:**
> "Lewandowski now above Benzema on all-time UCL scorers list" (linking to a stat graphic)

---

#### Hard Edge Cases

**Edge case 1 — Hot_take vs. Analysis**

A post cites one or two statistics but frames them to support a pre-formed conclusion rather than letting the evidence drive the argument.

> "Mbappe has more World Cup goals at 27 than Ronaldo and Messi combined at the same age — he's clearly on a different level."

Decision rule: ask whether the evidence is *load-bearing* or *decorative*. If you removed the stat and the post still makes the same assertion with the same confidence, the evidence is decorative → **Hot_take**. If the post's claim depends on the evidence and would collapse without it, it is load-bearing → **Analysis**. A single cherry-picked stat that exists to sound credible is decorative.

**Edge case 2 — News vs. Hot_take**

A post states a real statistic without linking a source, framing it as the poster's own point.

> "Mbappe now has more UCL goals than Ronaldo at the same age."

Decision rule: if the post includes a link to a credible source (news outlet, official stats site, Opta) and the title is neutral, it is **News**. If the stat appears in the post body without a source link — presented as the poster's own observation — it is **Hot_take**, even if the number is accurate.

**Edge case 3 — Reaction vs. Hot_take**

Posts beginning "Am I the only one who thinks..." sound emotional but are usually soliciting collective validation of an opinion, not expressing a time-stamped feeling about a specific event.

Decision rule: **Reaction** requires an identifiable triggering event that the post is responding to in the moment. If there is no specific event anchor, label it **Hot_take**.

---

### Data Collection Plan

**Source:** r/soccer posts and top-level comments collected via the Reddit JSON API (`/r/soccer/hot.json`, `/r/soccer/top.json?t=week`, and 3–5 specific match threads from the 2026 World Cup period).

**Target distribution:**

| Label | Target count | Rationale |
|---|---|---|
| Hot_take | 60 | Dominant label in soccer discourse; easy to oversample |
| News | 50 | Common but distinct; Reddit flair helps identify |
| Reaction | 50 | Concentrated in match threads |
| Analysis | 40 | Rarest; requires targeted search in post-match discussions |
| **Total** | **200** | |

**If a label is underrepresented:** If Analysis falls below 30 examples after the initial collection pass, supplement by searching r/soccer's "Discussion" flair for post-match tactical threads and pre-tournament preview posts, which have the highest density of argued takes.

**What to collect per example:** post title, post body, subreddit flair, upvote count, and whether it comes from a post or comment. Label and annotator confidence (high/low) will be added during annotation.

---

### Evaluation Metrics

**Primary — Macro F1-score**

Accuracy is not the right primary metric here because the label distribution is uneven. A model that predicts Hot_take for everything would score well on accuracy while being useless. Macro F1 treats each class equally regardless of support, so it penalizes a model that ignores the minority class (Analysis).

**Secondary metrics:**

- **Per-class F1** — reported for each label individually. Analysis F1 matters most: it is the rarest class and the one where failure is least acceptable.
- **Confusion matrix** — to identify which label pairs are hardest to separate. The expected hard pair is Hot_take vs. Analysis; high cross-prediction there confirms the edge case rule needs tightening or more annotated examples in that region.
- **Precision and recall for Analysis separately** — for a community tool, false negatives on Analysis (calling a good argued post Hot_take) are worse than false positives, so recall matters more than precision for that class.

**Accuracy as sanity check:** if macro F1 is good but accuracy is low, the model may be over-correcting for class imbalance. Accuracy is useful context, not a target.

---

### Definition of Success

**Minimum viable:** macro F1 ≥ 0.65 across all four classes, with per-class F1 ≥ 0.55 for Analysis. Below these numbers the classifier is not reliably distinguishing categories.

**Good enough for deployment:** macro F1 ≥ 0.75 with Analysis F1 ≥ 0.65 and Hot_take F1 ≥ 0.80. At this level the classifier works as a first-pass triage tool — flagging posts for human review rather than making final decisions.

**Target use case:** a community tool that surfaces the top Analysis posts from the last 24 hours needs Analysis recall ≥ 0.70 at macro F1 ≥ 0.70. Missing a genuinely argued post is more costly than surfacing an occasional hot take.

---

### AI Tool Plan

**Label stress-testing (before annotation begins)**

Before annotating any examples, use Claude to generate 10 posts that sit at the hardest label boundaries — 5 ambiguous between Hot_take and Analysis, and 5 ambiguous between News and Hot_take. The prompt will include the four label definitions and the decision rules from this document, with the explicit instruction not to resolve the ambiguity.

If any generated post cannot be cleanly assigned using the existing decision rules, the rule gets tightened before annotation starts. Catching definition problems here costs 10 minutes; catching them after 200 annotated examples costs hours of re-labeling.

**Annotation assistance**

I will use Groq's `llama-3.3-70b-versatile` to pre-label the full 200-example dataset before doing any manual annotation. The prompt will include the four label definitions and one clear example per label, which is the same definitions used as the zero-shot baseline classifier, and the model will be asked to output only the label name with no explanation.

After the model runs, I will review every prediction and override where I disagree. The dataset CSV will have two columns: `groq_prelabel` (the model's raw output) and `label` (my final decision). Rows where those two columns differ are reviewed first, since disagreements are the most likely edge cases. If the model agrees with me on fewer than 70% of examples, the label definitions or the prompt need revision before proceeding.

**Failure analysis (after evaluation)**

After the fine-tuned model runs on the test set, I will collect all wrong predictions — each one showing the post text, the true label, the predicted label, and the model's confidence score — and paste them into Claude with this prompt:

> "Here are posts our r/soccer classifier got wrong, each with the true label and predicted label. Identify the top 3 patterns in the mistakes — are errors concentrated in a particular label pair, a particular writing style, or a particular post length? Be specific about which examples support each pattern."

Before including any identified pattern in the evaluation report, I will verify it manually: the pattern must hold in at least 70% of the examples the LLM cites, and must not appear at similar rates in the correctly-classified examples. If it does appear in correct predictions too, it is not the cause of the errors. The LLM generates hypotheses; the manual check determines whether they are real.

---
