---
name: make-knowledge-cards
description: Convert pasted articles or local Markdown/TXT files into 5 to 8 single-idea knowledge cards, each with a title, core point, concise explanation, and a source-grounded example or self-test question. Use when the user asks to make knowledge cards, study cards, or 知识卡片 from text or Markdown/TXT files. Do not use for web page fetching, PDFs, Anki decks, or graphical interfaces.
---

# Make Knowledge Cards

Turn source text into a small set of durable, single-idea knowledge cards. Everything in a card must be traceable to the input.

## Input Scope

- Accept pasted text or a local `.md` / `.txt` file. Read the entire source before selecting knowledge points.
- Do not fetch URLs, parse PDFs, generate Anki packages, or build graphical interfaces. If the user supplies an unsupported source, say so briefly and ask for pasted text or a Markdown/TXT file.

## Procedure

1. Read the whole source and identify the genuinely important knowledge points: definitions, mechanisms, causal relationships, methods, constraints, and non-obvious distinctions. Skip filler, transitions, introductions, and repeated statements. Logistics (schedules, locations, contacts) and bare topic mentions without explanation are not knowledge points.
2. Deduplicate: when two passages teach the same point, keep the clearest or most complete version in one card.
3. Aim for 5–8 cards, ordered by importance or the logic of the source. Never pad to hit the range: if the source supports fewer distinct points, output fewer cards (or none when there is no substantive knowledge) and state that in one short line.
4. Give each card exactly one knowledge point. Split or drop any candidate that mixes unrelated ideas.
5. Check every card against the source. Remove details inferred beyond the text, including external background knowledge, added examples, extrapolations, and numbers not stated in the source.

## Card Format

Use this exact structure for each card:

```markdown
### 卡片 N：<标题>

- **核心知识**：一句话概括本卡唯一的知识点。
- **简明解释**：用 1–3 句话解释它是什么或如何运作，只使用原文信息。
- **例子 / 自测问题**：给出原文中的一个例子，或一道仅凭原文即可回答的自测问题；若原文既无例子也无足够依据出题，写「原文未提供例子或自测素材」。
```

- Make titles specific and self-contained, not generic labels such as "概念介绍".
- "简明解释" should add the mechanism, condition, or consequence stated in the source rather than restate "核心知识" verbatim.
- Prefer examples that appear in the source. Self-test questions must be answerable solely from the source; do not invent scenarios, data, or answers.
- Match the language of the source (Chinese source → Chinese cards, English source → English cards), including translating the field labels and the "原文未提供例子或自测素材" fallback above.

## Final Check

Before responding, confirm that every card covers a distinct, non-redundant point from the source; no card contains facts, examples, numbers, or claims absent from the source; the card count reflects available knowledge rather than a quota; and no unsupported input format was processed.
