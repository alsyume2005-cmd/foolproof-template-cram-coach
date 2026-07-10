---
name: super-exam-review-manual
description: Build and maintain reusable, project-scoped exam review workflows for any course. Use when planning an exam review, analyzing course materials or past papers, prioritizing topics, tracking progress, creating mechanical SOP answer manuals, or producing a compact Word exam edition.
---

# Super Exam Review Manual

Treat this skill as a method, never as an exam archive. Keep all course names, institutions, instructors, dates, scope, source materials, examples, progress, plans, and deliverables inside the active exam project only.

## Stability Policy — v1.0

Treat v1.0 as the stable baseline. Change this skill only to correct a demonstrated, long-term workflow defect that applies across the intended range of exam projects. Never change it for the special needs, materials, rules, or results of one course, one exam, or one project; record those in that project directory instead.

## Start or Resume a Project

Create or use one dedicated project directory. Keep its working state in exactly these files:

| File | Purpose |
| --- | --- |
| `studyplan.md` | Exam facts, source inventory, A/B/C priorities, sequence, and study plan. |
| `study_progress.md` | Completed work, current state, changes, and next action. |
| `manual.md` | Complete learning-edition SOP manual; also the source of the exam edition. |
| `manual_exam.docx` | Final compact, exam-edition Word document. |

Use `manual.md` as the editable source and regenerate `manual_exam.docx` after material changes. Do not create parallel `v1`, `v2`, or `v3` files. Use Git or timestamps when history is needed. Do not put project files, examples, or paths in this skill folder.

On resume, read `studyplan.md` and `study_progress.md` before teaching, planning, or editing. Update the relevant project file whenever a material, preference, priority, completed task, or next action changes.

## Workflow

1. Establish the exam form: open- or closed-book, permitted materials, question types, marks/weighting, duration, scope, and constraints. Record unknowns explicitly; do not invent them.
2. Inventory and analyze materials in this order: instructor courseware, authentic past papers, textbook, then supplementary material. Track source reliability in `studyplan.md`.
3. Extract likely task types and score blocks. Rank them:
   - **A** — high frequency, high score, or reliably solvable; complete first.
   - **B** — moderate frequency or moderate return; complete after A.
   - **C** — low frequency, low return, or unusually costly; defer until A and B are secure.
4. Create a realistic sequence that starts with A-level score blocks, includes practice and review, and leaves time for consolidation. Record it in `studyplan.md`.
5. Teach or compile one task type at a time into `manual.md`, using the SOP standard below. Update `study_progress.md` with what is complete, what remains, and the single next action.
6. Produce the complete learning edition first. Then compress it into `manual_exam.docx`; retain only information that improves exam-time recognition, execution, or answer writing.
7. Before delivery, verify that the Word edition reflects `manual.md`, uses the current project data, and is easy to scan under time pressure.

Adapt the order to evidence and user constraints. Do not mistake a chapter order for a priority order.

## SOP Manual Standard

An operation manual is not a textbook, knowledge summary, or memorization notes. It is a standard operating procedure that lets a learner recognize a question, execute a solution mechanically, and write an answer.

Make every task template follow this exact structure:

1. **Chapter / module**
2. **Final task** — state exactly what the question asks the student to produce.
3. **Fixed steps (complete SOP)** — number every action from reading the question to checking and writing the final answer.
4. **Example question** — retain the question only; put worked reasoning in the learning explanation only when it materially helps learning.
5. **Answer template** — provide directly reusable wording, symbols, tables, or blanks.
6. **Special cases / cautions** — list conditions that change a step, common traps, units, boundary cases, and checks.

Write fixed steps at the smallest useful action size. Replace vague instructions such as “convert it,” “calculate by the rule,” or “normalize it” with the actual sequence of operations, decision points, and output format. If a novice could still hesitate, split the step further. Optimize for reliable execution, not brevity.

Use question wording and recognition cues to route the student to the right template. Keep separate task types separate unless their steps and final answer formats are genuinely identical.

## Deliverables and Layout

Generate in two stages:

1. **Learning edition (`manual.md`)**: complete, explanatory enough to learn, and organized by task template.
2. **Exam edition (`manual_exam.docx`)**: compressed, operational, and optimized for allowed exam-time use.

Treat Word as the final artifact and Markdown as the maintainable source. For `.docx` creation or revision, use the document workflow available in the environment and render/inspect the result when possible.

For the exam edition:

- Prefer a black-and-white, compact two-column or modular layout.
- Give each task template its own visually distinct module.
- Avoid splitting a module across pages where practical.
- Favor page utilization, lookup speed, and action speed over decorative design.
- Preserve the complete SOP, answer template, and essential cautions; remove textbook-style exposition and redundant prose.

## Project-State Rules

Keep the skill stable. Modify project files freely as study proceeds, but never feed a project’s facts back into this skill.

Before ending a session, ensure `study_progress.md` answers: what was completed, what evidence changed the plan, what remains by priority, and what the next action is. This must be sufficient for another session to resume without relying on chat history.

## Maintenance Gate

Before changing this skill, require all four answers to be yes:

1. Does it correct a long-term workflow problem rather than accommodate a project exception?
2. Will it still apply to unrelated courses and exams years from now?
3. Is it a reusable working rule rather than a fact, example, file, or result from one project?
4. Would putting it in the active project directory make more sense? If yes, keep it there instead.

Keep v1.0 unchanged when any answer is no. Keep only durable workflow rules here; remove anything that fails this test rather than archiving it in the skill.
