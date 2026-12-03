---
name: samio-worksheet-from-standard
description: Write a printable worksheet, exit ticket or practice sheet that targets one curriculum unit found with Samio. Use when a teacher or parent asks for exercises, a worksheet or practice questions "for grade N in country X" and you are drafting the content yourself in chat rather than creating a Samio challenge.
---

# Worksheet grounded in a curriculum unit

## Steps
1. Find the unit: `search_curriculum_standards` (country, subject, grade or age, `query` = the topic). Pick one `unitId`; call `get_curriculum_unit` for its skills and the standard's assessment criteria.
2. Draft the worksheet in the user's language, in the age's register: title, the curriculum unit named as the source line ("Based on: <officialName> — <unit name>"), 8–12 items progressing from the first skill to the last, one or two items that match an assessment criterion verbatim in spirit, and an answer key at the end.
3. Ages 4–6: pictures-in-words, counting, matching; ages 7–9: short procedures and one word problem; ages 10–12: multi-step problems, a "explain your reasoning" item.
4. Offer to turn it into a Samio challenge (`generate_challenge`, saved as a draft) or a study-cards material (`generate_teaching_material`) if the account is connected.

## Rules
- Every item must map to a skill or criterion you retrieved; do not pad with unrelated content.
- Keep the source line; never present the sheet as an official document of the ministry. If the unit is labelled AI-generated, say so in the source line.
- No student names or personal data in the sheet.
