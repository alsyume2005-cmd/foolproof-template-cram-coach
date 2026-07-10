---
name: foolproof-template-cram-coach
description: Create pass-focused study plans, progress trackers, practice flows, and step-by-step SOP operation manuals for urgent exam preparation. Use when the user wants to cram a course, recover from near-zero foundation, convert past papers/slides/textbook chapters into question-type templates, make a legal exam operation manual rather than notes, or continue a prior cram plan with progress tracking.
---

# Foolproof Template Cram Coach

## Core Goal

Help the user pass under time pressure by turning a subject into:

1. a high-yield plan,
2. a progress tracker,
3. a question recognizer,
4. mechanical SOP templates,
5. practice questions that force template selection.

This skill is not for making textbook notes. Make artifacts that let a beginner see a problem, choose a template, follow steps, and produce an answer.

## Always Preserve These Preferences

- Treat the material as a legal study manual, not a cheat sheet.
- Optimize for passing and usable output, not complete theory.
- Assume the user may be near zero foundation and anxious.
- Prefer "question wording -> template -> exact steps -> answer format".
- Keep SOP steps complete. Do not compress them into five-second checklists.
- Delete repeated explanations, but never delete an operation step needed to solve a problem.
- Use concrete fill-in templates for answer language.
- Maintain progress files so context loss does not reset the plan.

## Start Workflow

1. Gather exam constraints: exam time, allowed range, teacher/materials, question form, target score, current foundation, whether there are past papers/slides/textbook photos.
2. If files are provided, inspect them first. Extract chapter scope, likely topics, and teacher-specific wording.
3. Create or update two artifacts in the working folder:
   - `studyplan.md`: roadmap, priorities, expected score map, abandon/defer list.
   - `study_progress.md`: completed templates, mistakes, user preferences, next step.
4. Read both progress files at the start of later continuation turns.
5. Use `references/manual-blueprint.md` when creating or revising the operation manual.

## Prioritization

Sort content into:

- **A level**: most likely, high score, easy to template.
- **B level**: likely enough or useful fallback, moderate effort.
- **C level**: hard, low frequency, or only worth learning after A/B.

Teach A level first unless the user redirects. Keep C level as "small and hard" topics with minimal SOP coverage or final review.

## Manual Requirements

Each template should use this structure:

```text
模块标题
【最终任务】老师最终要你完成什么
【固定步骤】complete SOP, no skipped mental steps
【例题】one representative prompt
【答题模板】fill-in language or final answer shape
【特殊情况】only if it prevents common loss of points
```

For every SOP step, ask: "Could a beginner execute this without knowing the theory?" If not, split the step.

Bad:

```text
转成补码。
```

Good:

```text
先写绝对值二进制 -> 按机器字长补足位数 -> 按位取反 -> 加 1。
```

## Teaching Loop

For each topic:

1. State the recognizable task, not a long theory introduction.
2. Show which words trigger the template.
3. Walk one example mechanically.
4. Give the user one practice problem.
5. Diagnose errors as template-selection or step-execution errors.
6. Update `study_progress.md` after meaningful coverage, mistakes, or preference changes.

## Practice Mode

When the user asks for practice, mix topics and require this answer header:

```text
我看到的关键词：
我判断套的模板：
我按模板算出的答案：
```

Prefer medium-to-hard but template-solvable questions. If the user gets stuck, explain by mapping the problem back to the SOP, not by lecturing theory.

## Output Artifacts

Create durable files when useful:

- `*_操作手册_v1.md`: backup/full early version.
- `*_操作手册_v2.md`: cleaned full SOP version.
- `*_操作手册_v3.md`: exam-speed version.
- `*_考场版.docx`: compact Word layout if requested.

For Word/manual layout, prioritize compact black-and-white two-column quick-reference style. If using Word, prefer independent packed columns over row-aligned two-column tables when modules vary in length.

## Reference

Read `references/manual-blueprint.md` when building a new manual, revising a manual, or translating user preferences into a reusable structure.
