# TakeMeter — Martial Arts Discourse Classifier

AI201 Project 3 | Fine-tuned text classifier for martial arts community posts

---

## Community Choice

I chose the martial arts community on Reddit (r/martialarts, r/MuayThai, r/karate, r/amateur_boxing). This community is a strong fit for a classification task because discourse varies enormously in a single thread — you'll find detailed technical breakdowns of training methodology, one-line assertions about which art is best, and personal stories about burnout or injury. These distinctions matter to community members who actively distinguish substantive posts from noise.

---

## Label Taxonomy

| Label | Definition |
|-------|-----------|
| `analysis` | The post makes a structured argument backed by specific reasoning, experience, or evidence about technique, training, or martial arts effectiveness. |
| `hot_take` | A bold, confident opinion stated without supporting evidence. The claim may be true but the post asserts rather than argues. |
| `reaction` | An immediate emotional response to a personal situation or experience with little to no argument. |

**Examples per label:**

**analysis:**
- "Kyokushin doesn't allow punches to the head which explains why their practitioners have poor boxing technique — the rule shapes their entire defensive posture."
- "Boxing's a great base for MMA. Most Muay Thai guys have a super limited understanding of punching mechanics and lateral movement."

**hot_take:**
- "BJJ is going to wreck your body long term. Want to stay healthy? Get a bike and start hiking."
- "Any instructor that doesn't want you to train with someone else is either super egotistical or has no confidence."

**reaction:**
- "I got fired. I was a Fortune 500 corporate executive and had to get stitches around my eyes. Then I started my own company and nobody can fire me."
- "Had the same with boxing...just had enough. I started judo and man...never looked back."

---

## Data Collection

**Source:** Reddit — r/martialarts, r/MuayThai, r/karate, r/amateur_boxing  
**Method:** Manual collection of posts and top-level comments from active threads  
**Labeling process:** Posts were labeled using the definitions above. Claude was used to pre-label batches, with every label reviewed and corrected manually before finalizing.

**Label distribution:**

| Label | Count |
|-------|-------|
| analysis | 48 |
| hot_take | 43 |
| reaction | 18 |
| **Total** | **109** |

Note: The dataset is below the 200-example target due to time constraints. The reaction class is underrepresented at 16%, which affected model performance on that class.

**Difficult-to-label examples:**

1. *"Any martial art that does hard sparring and competition will be legit and any that doesn't won't be."* — Could be analysis (making a claim about effectiveness) or hot_take (no evidence given). Labeled **hot_take** because no mechanism or experience supports the claim — it's pure assertion.

2. *"From what I've heard, it seems SO HIGHLY dependent on the instructor."* — Could be hot_take (opinionated) or reaction (personal impression). Labeled **hot_take** because it's making a general claim about how krav maga works, not expressing a personal feeling.

3. *"It's been downhill since the All Valley Karate Tournament of 1984."* — A Karate Kid joke. Could be reaction (emotional/humorous) or hot_take (irreverent opinion). Labeled **reaction** because it's a humorous emotional response to the discussion rather than an actual argument.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` (HuggingFace)  
**Training setup:** 3 epochs, learning rate 2e-5, batch size 16, weight decay 0.01, warmup steps 50  
**Hardware:** Google Colab T4 GPU  
**Split:** 70% train (76), 15% validation (16), 15% test (17), stratified by label

**Hyperparameter decision:** Kept the default learning rate of 2e-5, which is the standard starting point for fine-tuning BERT-family models. Did not increase epochs beyond 3 because with only 109 examples, additional epochs risk overfitting — the validation accuracy plateau confirmed this was the right call.

---

## Baseline

**Model:** Groq `llama-3.3-70b-versatile` (zero-shot)  
**Prompt approach:** Provided label definitions and one example per label, instructed the model to output only the label name.

Prompt used:
```
You are classifying posts and comments from martial arts communities.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument backed by specific reasoning, experience, or evidence about technique, training, or martial arts effectiveness.
Example: "Kyokushin doesn't allow punches to the head which explains why their practitioners have poor boxing technique..."

hot_take: A bold, confident opinion stated without supporting evidence or reasoning.
Example: "BJJ is going to wreck your body long term. Want to stay healthy? Get a bike and start hiking."

reaction: An immediate emotional response to a situation or experience with little to no argument.
Example: "I got fired. I was a Fortune 500 corporate executive and had to get stitches around my eyes..."

Respond with ONLY the label name.
```

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|-------|----------|
| Zero-shot baseline (Groq llama-3.3-70b-versatile) | 47.1% |
| Fine-tuned DistilBERT | 41.2% |

Fine-tuning resulted in a **regression of 5.9%** relative to the baseline. This is a meaningful finding discussed in the reflection below.

### Per-Class Metrics

**Fine-tuned model:**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | — | — | — | 8 |
| hot_take | — | — | — | 7 |
| reaction | — | — | — | 2 |

*(Fill in from your Colab classification_report output)*

**Baseline (Groq):**

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| analysis | 1.00 | 0.12 | 0.22 | 8 |
| hot_take | 0.55 | 0.86 | 0.67 | 7 |
| reaction | 0.20 | 0.50 | 0.29 | 2 |

### Confusion Matrix (Fine-Tuned Model)

*(See confusion_matrix.png)*

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|--|---------------------|---------------------|---------------------|
| **True: analysis** | — | — | — |
| **True: hot_take** | — | — | — |
| **True: reaction** | — | — | — |

*(Fill in the numbers from your confusion_matrix.png)*

### Wrong Predictions — Analysis

**#1: "I was shotokan as a youth. As an adult I realized I wouldn't be able to defend myself. Went into MT and hell yes you should do it."**
- True: reaction | Predicted: analysis
- Why it failed: This post contains a personal narrative arc (youth → adult realization → decision), which could structurally resemble an analysis post. The model likely picked up on the reasoning structure ("I realized... therefore...") without understanding that the content is personal experience, not evidence-based argument. This is a labeling boundary issue — the post sits between reaction and analysis.

**#2: "BJJ is going to wreck your body long term. Want to stay healthy? Get a bike and start hiking."**
- True: hot_take | Predicted: analysis
- Why it failed: The model may have associated health/injury language with analytical posts, since many analysis posts discuss long-term injury risk with reasoning. This post makes the same claim without any support, but the topic pattern confused the classifier. This is a data distribution problem — there were more analysis posts about injury than hot_take posts about it.

**#3: "Just stop. Go do something else. Not a big deal at all."**
- True: hot_take | Predicted: reaction
- Why it failed: Very short posts with imperative language ("just stop") don't give the model enough signal. The brevity and directive tone reads as emotional/reactive rather than opinionated. This reveals a systematic weakness: the model struggles with very short posts regardless of label.

### Sample Classifications

| Post (truncated) | Predicted Label | Confidence | Notes |
|------------------|----------------|------------|-------|
| "Kyokushin doesn't allow punches to the head which explains why their practitioners have poor boxing technique..." | analysis | — | Correct — specific causal reasoning |
| "Absolutely karate works. I have never been in a street fight because all the controlled fights I've done taught me how unpredictable fights are." | reaction | — | *(fill in)* |
| "BJJ is going to wreck your body long term. Want to stay healthy? Get a bike and start hiking." | analysis | 0.36 | Incorrect — should be hot_take |
| "Had the same with boxing...just had enough. I started judo and man...never looked back." | reaction | — | *(fill in)* |
| "Any instructor that doesn't want you to train with someone else is either super egotistical or has no confidence." | hot_take | — | *(fill in)* |

---

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn the distinction between *how* something is said (asserting vs. arguing vs. expressing) and *what* is said. What the model actually learned is closer to topic and length patterns.

The clearest evidence: the model consistently predicted "analysis" for injury-related posts regardless of whether they were reasoned arguments or bare assertions. It also predicted "reaction" for short posts regardless of whether they expressed emotion or just stated an opinion bluntly. The model learned surface features — topic words, post length, sentence structure — rather than the epistemological distinction between evidence-based argument and assertion.

This was partly a data problem: with only 109 examples and a reaction class of only 18, the model didn't see enough variation within each class to learn the boundary correctly. It also reflects a genuine difficulty in the task — the hot_take/analysis boundary is hard even for humans, and a model with limited training data will collapse that boundary toward whichever class is more frequent.

The regression relative to the baseline is explained by the same issue: Groq's llama model has seen enough text to have intuitions about what "sounds like" an argument vs. an assertion. DistilBERT fine-tuned on 76 examples did not have enough signal to beat that intuition.

---

## Spec Reflection

**One way the spec helped:** The warning about label imbalance ("aim for at least 20% per label") was directly useful — I caught that reaction was only 16% of my dataset before training and understood why the model would struggle with it. Without that framing I might have just blamed the model.

**One way implementation diverged:** The spec assumes 200+ examples as a baseline. I collected 109, which was below target. In practice the labeling process took longer than expected because the hot_take/analysis boundary required careful reading of every post — skimming wasn't possible. If I were doing this again I would collect more reaction examples specifically, since they were the hardest to find in sufficient quantity.

---

## AI Usage

1. **Label stress-testing:** Gave Claude my label definitions and asked it to generate 10 posts sitting on the hot_take/analysis boundary. Several generated examples I couldn't classify cleanly, which led me to tighten the decision rule: "if the claim stands alone with no supporting reasoning, it's hot_take even if the topic sounds analytical."

2. **Pre-labeling:** Used Claude to pre-label batches of 20-30 posts by providing the label definitions and unlabeled text. Reviewed every label before finalizing — corrected approximately 40%, mostly on the hot_take/analysis boundary. All corrections were made based on my own reading of the post against the decision rules.

3. **Failure analysis:** Pasted the wrong predictions from Section 4 into Claude and asked it to identify patterns. It identified two: (a) the model confuses hot_take and analysis on injury-related topics, and (b) it classifies short posts as reaction regardless of content. Verified both patterns by re-reading the wrong predictions manually — both held up.
