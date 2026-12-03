---
name: samio-lesson-planning
description: Plan a term or a week for a real class with Samio for Schools — topic plans, week lessons, teaching materials and challenges created in the teacher's own Samio account. Use when a connected teacher asks to plan lessons, build a term overview, generate a mind map / presentation / study cards, prepare a quiz for one of their classes, or asks how a class is doing on its plan.
---

# Lesson planning in the teacher's Samio account

Requires the connected account (see the `samio-setup` skill). Everything created here appears in the teacher's dashboard at schools.samiolearning.com; challenges are saved as drafts, so nothing reaches students unless the teacher asks to publish.

## Steps
1. `list_my_classes` → pick the class the teacher means (confirm if ambiguous). Use its `classId`, grade and `subjects`. Before creating a new plan, `list_topic_plans` for that class shows what already exists.
2. Ground the plan: `search_curriculum_standards` for the class's country, subject and grade, optionally with the teacher's topic as `query`. Note the `unitId`s you want the plan to hit.
3. Create the plan: `create_topic_plan` with `classId`, `subject`, `mode: "plan"` (week-by-week outline only, the default) or `mode: "auto"` (also a lesson, materials and a challenge for every week, several minutes), optional `weeks` and a one-paragraph `classProfile` (level, needs, interests the teacher mentioned).
4. Generation is asynchronous. Tell the teacher it is running, then poll `get_topic_plan` with the `planId` every minute or when they ask; report `progress.phase` and `percent`. Do not poll more often than once a minute.
5. For a specific week: `get_topic_plan_week` with `planId` and `weekNumber` → lesson, materials and challenges of that week. Summarise; link the dashboard when `dashboardUrl` is present.
6. Extra material for a week or topic: `generate_teaching_material` with `materialType` from `list_material_types` (`mindmap`, `presentation`, `didactic_material`, `study_cards`), `topic`, `classId` (or `subject` + `gradeLevel`), `unitId` when you have one. Poll `get_teaching_material`. `list_teaching_materials` finds earlier ones.
7. A quick quiz: `generate_challenge` with `classId`, `subject`, `count` (≤ 10), optional `exerciseTypes`, `unitId`, `topic`. Leave `publish` false (a draft) unless the teacher explicitly asks to publish to the class. Exercises are generated in the background (1–5 minutes): poll `get_challenge` with the `challengeId` after about a minute and show the items so the teacher can review the draft.
8. "How is the class doing?": `get_class_curriculum_progress` (coverage of the curriculum for a subject) and `get_class_app_path` (the chapters students follow in the Samio app, one per plan week, and how many students are on track, behind or ahead).

## Rules
- Confirm the class and the subject before creating anything; creations count against the school's plan.
- Never claim to see students: the tools expose class names, student counts and class-level counts only, never names or individual results.
- Quote the curriculum units the plan targets so the teacher can check alignment.
- If a tool answers `AGENT_SCHOOL_QUOTA_EXCEEDED` or `PLAN_LIMIT_REACHED`, explain the limit and stop; do not retry.
