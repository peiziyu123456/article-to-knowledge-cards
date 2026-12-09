---
name: make-knowledge-cards
description: Convert article text pasted into the conversation, or a local Markdown (.md) or plain text (.txt) file, into 5-8 knowledge cards. Each card holds exactly one knowledge point and contains a title, the core knowledge, a plain-language explanation, and an example or a self-test question. Use when the user asks to turn an article, blog post, lecture notes, or a .md/.txt file into knowledge cards, study cards, review cards, flashcards, or condensed key points for learning, teaching, or exam review. Does not fetch web pages, read PDF or Word files, export to Anki, or produce a graphical card deck.
---

# Make Knowledge Cards

Turn one source text into a small set of high-value knowledge cards.

## Scope

Supported input:

- Article text pasted into the conversation.
- A local Markdown (`.md`) or plain text (`.txt`) file.

Out of scope. Say so in one line and offer the closest alternative; never pretend the unsupported input was processed:

- Web pages: ask the user to paste the body text.
- PDF or Word: ask for a `.md` / `.txt` version or pasted text.
- Anki export, HTML deck, or any graphical card UI: deliver the Markdown cards instead.

## Workflow

1. **Read the whole source first.** For a file, read to the end before writing anything; for pasted text, do not start from the opening paragraph only.
2. **Extract candidate knowledge points** using the keep/drop rules below.
3. **Deduplicate and size.** Merge restatements, then decide the final count.
4. **Write the cards** in the template below.
5. **Verify every claim** against the source and delete anything unsupported.
6. **Deliver** the Markdown block in the reply, or to a file when the user asks for one.

## What counts as knowledge

Keep a passage only if it answers at least one of these:

- **Definition**: what a term, category, or component is.
- **Mechanism**: why something happens, the cause or principle behind it.
- **Method**: how to do it, the steps, the procedure.
- **Condition**: when it applies, prerequisites, scope, exceptions, limits.
- **Number**: a threshold, ratio, dosage, date, or measured value that changes a decision.
- **Misconception**: a common error, or the contrast between two easily confused things.

Drop: background and scene-setting, anecdotes, greetings, marketing language, restated introductions and conclusions, transitional sentences, and the author's mood or personal feelings unless the article is about those.

## How many cards

- Default target is 5-8. Treat this as a range, not a quota.
- If the source holds fewer valid points, output fewer, then add one line such as "原文有效知识点只有 3 个，未凑满 5 张。" Never pad with generic knowledge the source does not contain.
- If the source holds zero or one valid point (a notice, an announcement, a greeting, a list of links), do not build a deck. Say plainly that the text carries no extractable knowledge and state what kind of material would work.
- Never exceed 8. If the source carries more than 8 valid points, keep the 8 that a reader most needs to act on or be tested on, and say which topics were left out.
- One card = one point. Several paragraphs describing the same rule stay one card. Split only when a card would otherwise need two independent conclusions.
- Order the cards the way a learner should meet them: definition and mechanism first, then method, then conditions and edge cases.

## Card template

Use four labels, in this order. Label language follows the source language.

English source:

```markdown
## Card 3 | The knowledge point itself, not a topic label

**Core knowledge**: One complete, standalone sentence.

**Plain explanation**: Two to four sentences on what it means, why it matters, and how it relates to the rest.

**Example / self-test**: A concrete example, or one question plus a one-line answer.
```

Chinese source:

```markdown
## 卡片 3 | 知识点本身，不是话题名

**核心知识**：一句完整、独立成立的话。

**简明解释**：二到四句，说明它是什么、为什么重要、和前后内容的关系。

**例子 / 自测**：原文中的例子，或一道问题加上一行答案。
```

Rules for each field:

- **Title**: name the point itself ("Diminishing marginal utility"), not the section it came from ("Economics basics"). Keep it short: about 20 characters in Chinese, 8-10 words in English.
- **Core knowledge**: one sentence. If it needs two "and"s, it is two cards or zero cards.
- **Plain explanation**: no new facts. Every claim must be traceable to the source. No invented figures, names, dates, or studies. When two source sentences need connecting, the bridge is a restatement of them, not new physics, statistics, or history.
- Keep the source language, technical terms, units, and figures exactly. Keep commands, file paths, and identifiers in backticks.
- **Example / self-test**: take examples from the source. If the source has no usable example, write a self-test question answerable only from the source. Never invent an example the source does not support, and never ask a question the source cannot answer.
- Preserve the author's position. Do not add outside knowledge, your own opinion, or "you should also know" extras.

## Verification before delivering

Check each card, then fix or delete:

1. Point to the sentence in the source that supports it. No sentence, no card.
2. One card, one conclusion. Two cards stating the same rule get merged.
3. No card states a fact that only you know.
4. Count is 5-8, or the shortfall is explained.

## Output format

```markdown
# <Article title or inferred topic> - Knowledge Cards

Source: pasted text / `notes.md` · 6 cards

---

## Card 1 | ...

**Core knowledge**: ...

**Plain explanation**: ...

**Example / self-test**: ...

---

## Card 2 | ...
```

Chinese source uses the matching header: `# 《标题》知识卡片` and `来源：粘贴文本 / notes.md · 共 6 张`.

When the user asks to save the result, write a Markdown file named `<source-name>-knowledge-cards.md` beside the source file, or in the current working directory for pasted text, and keep the same structure.

## Example card

Source sentence: "咖啡因的半衰期约为 5 小时，因此下午 3 点喝下的咖啡，到晚上 11 点体内仍残留约四分之一的咖啡因。"

```markdown
## 卡片 2 | 咖啡因半衰期约 5 小时

**核心知识**：咖啡因在体内的半衰期约为 5 小时，即摄入后每过 5 小时体内残留量减半。

**简明解释**：按 5 小时计算，下午 3 点喝下的咖啡到晚上 11 点（8 小时后）仍残留约四分之一，所以下午的咖啡会影响夜间睡眠。

**例子 / 自测**：晚上 11 点体内还剩多少咖啡因？约为下午 3 点时的四分之一。
```
