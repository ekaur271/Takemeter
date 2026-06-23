# TakeMeter Planning Document
## AI201 Project 3

---

## Community

I chose the martial arts community on Reddit, primarily r/martialarts, r/MuayThai, and r/karate. This community is a strong fit for a classification task because discourse varies enormously in quality and type — the same thread can contain a detailed technical breakdown of Kyokushin training mechanics, a one-line hot take about BJJ destroying your joints, and an emotional personal story about burning out after two fights. These distinctions are meaningful to community members: regulars actively distinguish between people who "actually train" and post substantive content versus people who just assert opinions or share feelings.

---

## Labels

**analysis** — The post makes a structured argument backed by specific reasoning, personal experience, or verifiable evidence about technique, training methodology, or martial arts effectiveness.
- Example 1: "Kyokushin doesn't allow punches to the head which explains why their practitioners have poor boxing technique — the rule shapes their entire defensive posture and habit formation."
- Example 2: "Boxing's a great base for MMA. Most Muay Thai guys have a super limited understanding of punching mechanics and lateral movement — if you go in and learn Muay Thai basics from the bottom, they won't know what to do with you."

**hot_take** — A bold, confident opinion stated without supporting evidence or reasoning. The claim may be true but the post asserts rather than argues.
- Example 1: "BJJ is going to wreck your body long term. Want to stay healthy? Get a bike and start hiking."
- Example 2: "Any instructor that doesn't want you to train with someone else is either super egotistical or has no confidence."

**reaction** — An immediate emotional response to a personal situation, event, or experience with little to no argument or reasoning.
- Example 1: "I got fired. I was a Fortune 500 corporate executive and had to get stitches around my eyes from sparring. Then I started my own company and nobody can fire me."
- Example 2: "Had the same with boxing...just had enough. I started judo and man...never looked back. Judo is fantastic."

---

## Hard Edge Cases

**The hardest boundary: hot_take vs analysis**

Ambiguous example: "Any martial art that does hard sparring and competition will be legit and any that doesn't won't be."

This could be analysis (it's making a claim about what makes martial arts effective) or hot_take (there's no evidence, just assertion). 

Decision rule: If the post provides a specific mechanism, comparison, or experience that would support the claim even if you removed the opinion framing, label it analysis. If the claim stands alone as a statement with no supporting reasoning — even if it sounds plausible — label it hot_take. The example above is hot_take: it asserts a rule without explaining why or giving examples.

**Short posts vs reactions:** A one-sentence dismissal ("Just stop. Go do something else.") could be a hot_take or a reaction. Decision rule: if the post is responding to someone's emotional situation with advice, it's hot_take. If it's expressing the poster's own feeling or experience, it's reaction.

---

## Data Collection Plan

- **Source:** Reddit — r/martialarts, r/MuayThai, r/karate, r/amateur_boxing
- **Method:** Manual copy-paste of posts and top-level comments from active threads
- **Target:** ~70 analysis, ~70 hot_take, ~60 reaction (aiming for balance)
- **If underrepresented:** Seek out specific thread types — personal story threads for reaction, debate threads for hot_take, technique question threads for analysis
- **Final dataset:** 109 labeled examples (below the 200 target due to time constraints — acknowledged as a limitation)

---

## Evaluation Metrics

**Primary:** Per-class F1 score for each label, not just overall accuracy. This matters because the dataset has class imbalance (reaction is underrepresented at ~16%) — a model that ignores reaction entirely could still achieve decent accuracy. F1 catches this.

**Secondary:** Confusion matrix to identify which label pairs are being confused and in which direction.

**Why not accuracy alone:** With 3 classes and imbalanced data, a model predicting only "analysis" would get ~44% accuracy. Accuracy alone would not reveal this failure.

---

## Definition of Success

A classifier would be genuinely useful if:
- Overall accuracy ≥ 65% on the test set
- No per-class F1 below 0.50 (the model must learn all three distinctions)
- Fine-tuned model meaningfully outperforms the zero-shot baseline

These thresholds are conservative given the small dataset size. With 109 examples, perfect performance is not expected — the goal is to show that fine-tuning adds signal over a general-purpose LLM.

---

## AI Tool Plan

**Label stress-testing:** Used Claude to generate boundary posts between hot_take and analysis to pressure-test label definitions before annotating. Several generated examples revealed that short assertive posts with a single statistic were genuinely ambiguous — this led to the decision rule documented above.

**Annotation assistance:** Used Claude to pre-label batches of 20-30 posts at a time using the label definitions. Reviewed and corrected every pre-assigned label before finalizing. Approximately 60% of pre-labels were accepted as-is; 40% were corrected, mostly on the hot_take/analysis boundary.

**Failure analysis:** Plan to paste wrong predictions into Claude after training to identify systematic patterns, then verify those patterns by re-reading the examples manually.
