# Project Planning — TakeMeter

## Milestone 1: Community, Labels, and Taxonomy

---

### Community: r/soccer

**Why this community:** Posts and comments vary dramatically in how grounded they are in evidence. A single news event (a transfer, a match result, a VAR decision) can produce all four label types within the same thread, which means diverse training data is easy to collect.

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
A post whose primary function is sharing a piece of external content such as a goal clip, a stat graphic, a journalist's quote, an official transfer announcement, a match result but without any personal argument added. The title acts as a headline.

**Clear example:**
> "Lewandowski now above Benzema on all-time UCL scorers list" (linking to a stat graphic)

---

### Borderline Case and Decision Rule

**Ambiguous post:**
> "Mbappe has more World Cup goals at 27 than Ronaldo and Messi combined at the same age."

This could be **News** (it cites a real, verifiable stat) or **Hot_take** (it is framed to imply a GOAT argument without stating one directly, and the stat is cherry-picked).

**Decision rule:** If the post links to or clearly cites a primary source (a news outlet, official stats site, or match data), and the title acts as a neutral headline, label it **News**. If the stat is stated in the post body itself without a link, presented as the poster's own point rather than a report, label it **Hot_take**. A stat used as a rhetorical weapon rather than as part of a structured argument is Hot_take, not Analysis, even if the number is accurate.

A second borderline type: posts beginning "Am I the only one who thinks..." These read like Reaction but are usually asking for collective validation of an opinion. Label them **Hot_take** — the emotional framing is a stylistic choice, not evidence that the post is event-triggered.

---

### Mutual Exclusivity Check

| Scenario | Assigned Label | Reasoning |
|---|---|---|
| Goal clip post with no comment | NEWS | Conveying content, no argument |
| "VAR has ruined football" with no reasons | HOT_TAKE | Assertion, no evidence |
| "VAR has ruined football — here's why: [5 stats]" | ANALYSIS | Structured argument with evidence |
| "I CANNOT BELIEVE THAT JUST HAPPENED" after a match | REACTION | Feeling-first, event-specific |
| Stat post with no source, framed as a flex | HOT_TAKE | Decorative evidence, not structured argument |
| Match result post with score and link | NEWS | Headline function, no personal claim |

These categories are mutually exclusive in the vast majority of cases. The main overlap risk is HOT_TAKE vs. ANALYSIS (distinguished by whether evidence is load-bearing) and NEWS vs. HOT_TAKE (distinguished by whether a source is cited and the title is neutral). Both ambiguities have explicit decision rules above.

---