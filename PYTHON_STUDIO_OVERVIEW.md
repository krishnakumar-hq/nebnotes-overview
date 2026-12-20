# NEB Notes Nepal — Python Content Studio Overview

The NEB Notes Nepal Python Content Studio is a desktop authoring workspace used by project maintainers to prepare, organise, review and stage structured learning content for the NEB Notes Nepal platform.

It supports the editorial workflow behind the student-facing website. It is **not** the student learning website, and saving a draft in the Studio does not automatically publish that material to students.

The public overview repository contains documentation only. It does not distribute the Studio executable, its source code, private configuration, credentials or administrator access.

## What the Studio is used for

The Studio is designed around the curriculum destination first. An editor selects the lesson and then prepares one or more independent resources for that lesson.

### School curriculum

The school workflow follows:

**Programme → Grade → Stream → Subject → Chapter → Topic / Subtopic**

A chapter can have separate resources such as:

- Chapter notes
- Very short, short and long answers
- Conceptual, definition and vocabulary questions
- Diagram-based and comprehension questions
- Critical-thinking, grammar and writing questions
- Numericals and derivations
- Important questions
- Assignments and model question papers
- Multiple-choice questions (through the dedicated MCQ manager)

Changing the selected resource type is intended to return to the matching item for the same lesson, rather than replacing every other resource in that chapter.

### TU B.Sc. CSIT

The Bachelor's workflow follows:

**Programme → Semester → Official Course → Unit → Topic / Subtopic**

The Course ID is a curriculum registry identifier. It should come from the selected official course, not from a guessed value. The existing-resource manager is for managing records already present in the supported data sources; it is not the normal path for creating a new lesson.

## Main authoring tools

| Tool | Purpose |
|---|---|
| **Markdown + LaTeX Source** | The primary writing area for lesson text, headings, lists, tables and mathematical notation. |
| **Visual content order** | An optional way to arrange separate headings, paragraphs, equations, tables, diagrams and attachments. |
| **Templates** | Insert a starter outline at the text cursor. They do not generate completed academic answers. |
| **Optional metadata (Advanced)** | Structured fields for resource-specific data such as marks, difficulty, assignment parts and model-paper sections. |
| **Lesson drafts** | Keep separate resources associated with a selected lesson. |
| **MCQ bank** | Create, import, preview and save chapter-linked MCQ drafts. |

For ordinary chapter notes, explanations and worked solutions, Markdown + LaTeX is the recommended authoring method. Visual blocks are optional; authors do not need to create a separate block for every paragraph or inline formula.

## Understand the save and publishing actions

These actions have different effects. They must not be treated as interchangeable.

| Action | What it does | Does it make content public? |
|---|---|---|
| **Save Draft** | Saves the current supported lesson item on the editor's computer. | No. |
| **Save to Cloud** | Stores a private working draft for later retrieval by authorised Studio users. | No. |
| **Preview in website renderer** | Displays a preview of the item using the website's rendering experience. | No. |
| **Publish · Create GitHub PR** | Creates a reviewable pull request for supported repository-backed content. | No. A pull request must be reviewed, pass required checks, be merged and successfully deployed. |
| **Update in D1 (Admin)** | Updates an existing supported managed database record when an authorised administrator uses the correct workflow. | It updates that data source; the result must still be checked on the website. |
| **Existing CSIT Resources** | Manages supported CSIT records that already exist. | It is not a new-lesson or general publishing action. |

A preview is not a publication. A saved private draft is not a publication. Creating a GitHub pull request is not the same as merging it or deploying the website.

Only use a publishing route that explicitly supports the selected content type and source.

## MCQ publishing: important limitation

The dedicated MCQ manager currently supports:

- Writing one MCQ with a question, four options, answer key, explanation, marks and difficulty.
- Importing a batch of questions from structured plain text.
- Reviewing questions that are incomplete or need checking.
- Saving each question as an individual private draft associated with its selected school lesson.
- Reopening private MCQ drafts and previewing a question.

**New MCQs are not published to the student website by this workflow.**

The MCQ manager's public-publishing action is deliberately disabled. The MCQ and its answer key remain in private draft storage. The general **Publish · Create GitHub PR** action in the lesson composer does not bypass this restriction and does not publish an MCQ saved through the dedicated MCQ manager.

Public MCQ release requires a separately implemented and verified answer-checking flow that does not expose correct answers to the student-facing client. Until that work is completed, treat every newly authored MCQ as a private draft, not a live question.

## Editorial quality principles

Before content is staged for publication:

1. Confirm the exact grade, stream, subject, chapter or CSIT course and unit.
2. Check question statements, options, answer keys, explanations and marks.
3. Verify formulas, symbols, units, calculations and derivation steps.
4. Check diagrams, captions, tables, attachments and reading order.
5. Use identifiable curriculum or official references where appropriate.
6. Preview the content and review the final destination.
7. Keep private drafts separate from published material.

The Studio supports the editorial process; it does not independently guarantee that academic content is correct. Subject-matter review remains necessary.

## Intended audience and availability

This documentation is intended for NEB Notes Nepal project maintainers and authorised content editors. Access to the working application and its connected services is managed separately from this public documentation repository.

The Studio's features and available publishing routes can change between releases. A feature described here should not be assumed to be enabled in every installed version. In particular, public MCQ publishing remains disabled in the workflow described above.

## Related documentation

- [Python Content Studio Authoring Guide](PYTHON_STUDIO_AUTHORING_GUIDE.md)
- [NEB Notes Nepal project overview](README.md)
- [NEB Notes Nepal learning platform](https://nebnotes.pages.dev)

---

**NEB Notes Nepal**  
*Learn Clearly. Practice Smartly. Achieve More.*
