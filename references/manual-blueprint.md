# Manual Blueprint

Use this blueprint to create an exam SOP manual for any subject.

## Required Files

Create these in the user's working folder unless a better local convention exists:

```text
studyplan.md
study_progress.md
<subject>_操作手册_v1.md
<subject>_操作手册_v2.md
<subject>_操作手册_v3.md
<subject>_考场版.docx
```

Use versions this way:

- `v1`: preserve the initial broad manual or source rewrite.
- `v2`: fuller SOP version after de-duplication and correctness audit.
- `v3`: exam-speed source with compact modules and fill-in answer templates.
- Word: layout-only final polish unless the user requests content edits.

## Study Plan Shape

Include:

```text
目标：
考试时间：
考试范围：
题型/形式：
目标分数：
当前基础：

总步骤：
1. ...

优先级：
A：最常考、最好套模板、最可能涨分
B：次常考或中等难度
C：小而难、最后补

预计得分：
模板名 -> 预计可拿分

放弃/只保底列表：
...

下一步：
...
```

## Progress File Shape

Include:

```text
Last updated:

已完成：
- ...

用户易错：
- ...

用户偏好：
- 需要傻瓜式 SOP，不要抽象口诀。
- 不要把完整步骤压成五秒版。
- 不要大段理论，优先能照着做。
- 保留特殊情况和标准答题模板。

下次继续：
- ...
```

## Recognizer

Put a recognizer at the front of the manual:

```text
看到这些词 -> 翻哪个模板
```

Examples:

```text
Cache / Tag / 组相联 -> Cache 地址格式
补码 / 溢出 -> 补码加减
DMA / 中断 / I/O -> 输入输出模板
```

Then each module should have a second-level recognizer based on the final task:

```text
最终任务：求地址格式 / 求 EA / 判断操作数位置 / 设计字段位数 / 写流程
```

## Module Structure

Use this exact order when possible:

```text
### 模块标题

【最终任务】
老师最终要你完成什么。

【固定步骤】
1. ...
2. ...
3. ...

【例题】
只保留一个代表性题目。v2 can include worked solution; v3 should usually keep prompt only.

【答题模板】
因此 ______ 为 ______，所以 ______。

【特殊情况】
- one or two high-risk caveats.
```

## SOP Quality Rules

Do:

- Split every hidden mental operation into explicit steps.
- Include formulas only with "when to use" and "how to substitute".
- Use fill-in answer templates for subjective answers.
- Keep one representative example per question type.
- Preserve special cases that prevent mistakes.

Avoid:

- Knowledge summaries masquerading as manuals.
- Pure memory aids, slogans, and "five-second" checklists.
- Repeating the same trigger words inside every module after the front recognizer.
- Multiple examples per type unless the user asks for drill.
- Saying "calculate according to the rule" without writing the rule.

## Layout Rules For Exam Version

- Black and white.
- Compact.
- Two-column if possible.
- Modules can be packed independently in each column.
- No decorative cards or heavy borders.
- Minimal blank space.
- Content changes stop once the user freezes content; only layout changes afterward.
