# NEB Notes Nepal — Python Content Studio Authoring Guide

This guide explains how an authorised content editor should organise lessons and use the main Python Content Studio authoring controls. The Studio is a maintainer tool; it is separate from the student-facing website.

> **Publication warning:** normal lesson drafts, private Cloud Drafts and previews are not automatically public. New MCQs are private drafts only in the current workflow. Their public-publishing control is disabled for answer-key security.

## 1. Select the lesson before writing

Choose the destination first. It determines where the resource belongs.

### School Grades 6–12

Select, in order:

1. **Programme:** School Grades 6–12.
2. **Grade:** for example, 12.
3. **Stream:** Science, Management, Humanities, Education, Law or the applicable general category.
4. **Subject:** for example, Physics.
5. **Chapter / lesson:** for example, Chapter 25 — Recent Trends in Physics.
6. **Topic / Subtopic:** optional subdivisions within the chapter.

Example destination:

| Field | Example |
|---|---|
| Programme | School Grades 6–12 |
| Grade | 12 |
| Stream | Science |
| Subject | Physics |
| Chapter | 25 — Recent Trends in Physics |
| Topic | 25.1 Earthquake |
| Subtopic | Magnitude scales |

Chapter Notes, Short Answers, Long Answers, Numericals and other resources can be separate items under the same chapter.

### TU B.Sc. CSIT

Select:

1. **Programme:** TU B.Sc. CSIT.
2. **Semester:** 1–8.
3. **Course:** choose the official registered course.
4. **Unit:** choose the unit within that course.
5. **Topic / Subtopic:** optional.

The Course ID is an internal curriculum identifier supplied by the selected course. Do not guess or invent one. The current catalogue uses TU B.Sc. CSIT; do not treat an unregistered programme label as a valid course.

## 2. Choose the resource type

The resource type tells the Studio what kind of item you are writing. It does not mean that other types in the same lesson should be deleted.

| Resource type | What belongs in it |
|---|---|
| **Chapter notes** | Full topic or chapter teaching notes, explanations, examples and formulas. |
| **Very short answer** | A direct factual answer, usually a phrase or a few lines. |
| **Short answer** | A concise explanation or a few logical points. |
| **Long answer** | A developed answer with explanation, steps or subheadings. |
| **Conceptual question** | Reasoning or explanation of a concept. |
| **Definition / Vocabulary** | Precise definitions or term meanings. |
| **Diagram-based question** | A question that requires a labelled diagram or visual interpretation. |
| **Comprehension question** | An answer based on a supplied passage or source. |
| **Critical-thinking question** | Analysis, inference, evaluation or justification. |
| **Grammar / Writing question** | Language analysis or a writing task. |
| **Numerical question** | Given data, required quantity, formula, working and final answer. |
| **Derivation / Proof** | A mathematical or scientific derivation or proof. |
| **Important question** | An exam-priority question with supporting context. |
| **Assignment with solution** | An assignment with questions, parts and solutions. |
| **Model question paper** | An examination paper with structured sections and marks. |
| **Bachelor course resource** | A TU B.Sc. CSIT resource linked to a selected course and unit. |

For a question item, place the question statement in **Question / prompt**. Put the answer, explanation or worked solution in the main Markdown + LaTeX editor.

### Switch between resource types

The lesson workspace is designed to save the current item under its original lesson and resource type, then reopen the matching item when you return to that type.

For example:

1. Write Chapter Notes for Grade 12 Physics, Chapter 25.
2. Change the resource type to Short Answer and write a separate answer.
3. Change to Long Answer and write another item.
4. Return to Chapter Notes.
5. Return to Short Answer.

The notes and answers should remain separate. Use **New item in this lesson** when you need another question of the same type.

If a save fails, the updated workspace is designed to cancel the switch and keep the current editor content visible rather than clearing it. Resolve the save error before continuing. Do not close the application while an unsaved-item warning is present.

Normal lesson drafts and MCQ drafts use different storage workflows. The MCQ manager's **Load private drafts** action is used to retrieve its private MCQ items.

## 3. Write in Markdown + LaTeX Source

For normal lessons, use **Markdown + LaTeX Source**. It is the primary writing area. You can write a complete chapter in one document; you do not need to create one visual block for every paragraph.

Example:

~~~markdown
# Chapter 25: Recent Trends in Physics

## 25.1 Earthquake

An earthquake is the sudden shaking of the Earth's surface.

### 25.1.1 Introduction

Earthquakes occur due to the sudden release of energy
within the Earth.

### 25.1.2 Magnitude Scales

The Richter magnitude scale is represented by $M_L$.

The amplitude ratio can be expressed as:

$$
\frac{A_2}{A_1}=10^{M_2-M_1}
$$

**Important:** Magnitude is measured on a logarithmic scale.
~~~

### Headings and numbered sections

Use Markdown headings for numbered chapter sections:

- **# Chapter 25** — chapter heading.
- **## 25.1 Earthquake** — section heading.
- **### 25.1.1 Introduction** — subsection heading.

Do not put a bare **25.** on a line when you mean a heading. Markdown can interpret a number followed by a period as an ordered-list item.

### Mathematical notation

| Use | Syntax |
|---|---|
| Inline mathematics | $M_L$ |
| Another inline example | $v=f\lambda$ |
| Display equation | Double-dollar delimiters on separate lines |
| Fraction | \(\frac{a}{b}\) |
| Text inside an equation | \(\text{unit}\) |

A standalone equation should use the double-dollar display delimiters on their own lines:

~~~latex
$$
\frac{A_2}{A_1}=10^{M_2-M_1}
$$
~~~

Check all subscripts, superscripts, braces, units and numerical values against the source. The editor can identify some syntax problems, but it cannot infer missing scientific data reliably.

## 4. Understand Visual content order (Ordered Blocks)

**Visual content order** is an optional block-based view of the same lesson body. It represents the order in which students should read the content.

| Block | Use it for |
|---|---|
| **Section Heading** | A chapter section such as 25.1 Earthquake. |
| **Paragraph / Text** | Normal prose, Markdown, lists and inline mathematics. |
| **Equation (LaTeX)** | A standalone displayed formula. |
| **List / Procedure** | Steps, methods or bullet points. |
| **Data Table** | Rows and columns of information. |
| **Image + Caption** | An image with a caption and alternative text. |
| **Diagram** | A diagram or schematic. |
| **PDF Attachment** | A supporting PDF document. |
| **PowerPoint (PPTX)** | A slide deck. |
| **Word Document (DOCX)** | A Word document. |
| **Audio Resource** | Audio learning material. |
| **Video / Embed** | A video or embedded resource. |
| **Learning Link** | A relevant external learning resource. |
| **Code Example** | A programming example. |
| **Notice / Callout** | An important note or warning. |

To add and arrange blocks:

1. Select a block type in **Add block**.
2. Click **+ Add Block**.
3. The new block is inserted after the selected row. If no row is selected, it is inserted at the end.
4. Select a row to edit its details.
5. Drag rows or use **Up / Down** to change the reading order.
6. Use **Duplicate** to copy a block or **Delete** to remove the selected block.

**Paragraph / Text** is for normal writing and inline mathematics, such as $M_L$ in a sentence. **Equation (LaTeX)** is for a standalone formula. You do not need an Equation block for every mathematical symbol.

Both tabs work with the same lesson body. Use Markdown + LaTeX as the main method unless arranging individual blocks is genuinely easier.

## 5. Templates

Templates are starter outlines.

1. Select the lesson and resource type.
2. Click **Templates…** in the source editor toolbar.
3. Choose the relevant template.
4. It is inserted at the current text cursor.
5. Replace the placeholder text with accurate subject content.

A template does not change the resource type, create a new lesson, save to Cloud or publish anything. It does not generate finished academic answers.

A Notes template might provide headings for Introduction, Definitions, Explanation, Examples, Important Points and Summary. A question template may provide a question-and-answer structure. Edit the inserted text to suit the actual lesson.

## 6. Optional metadata (Advanced) and author information

### Optional metadata (Advanced)

This panel contains structured fields, commonly represented as JSON. It is not the normal writing area.

It may hold fields such as:

- Question marks and difficulty.
- Given data and intermediate working.
- Assignment subquestions.
- Model-paper sections and mark allocations.
- Resource-specific metadata and attachment information.

Most authors should leave Advanced closed. Open it only when a resource requires a structured field that has no dedicated visible control. Invalid structured data must be corrected before publication.

### Instructor / Author

An author or attribution field is not the same as an instructor account. It does not create a teacher login or grant permissions. Leave the default attribution unchanged unless the displayed authorship should genuinely be different.

## 7. MCQs: author, import, save and publish

Use **MCQ bank for this chapter…** after selecting the correct School Grade, Stream, Subject and Chapter. The manager carries the lesson destination into the MCQ workflow, including Topic and Subtopic when supplied.

### Create one MCQ

1. Open **MCQ bank for this chapter…**.
2. Click **New MCQ**.
3. Write the question.
4. Enter options A, B, C and D.
5. Select the correct answer.
6. Add an explanation, marks and difficulty.
7. Use **Preview as Student** or **Preview in Website Renderer** to inspect the presentation.
8. Click **Save Cloud Draft**.

### Import a batch, such as 22 MCQs

The importer expects a numbered question, four labelled options, an Answer/Key line, and optional Explanation and Marks.

~~~text
1. What is the SI unit of force?

A) Joule
B) Newton
C) Watt
D) Pascal

Answer: B
Explanation: Force is measured in newtons.
Marks: 1

2. Which quantity is a vector?

A) Speed
B) Distance
C) Velocity
D) Time

Answer: C
Explanation: Velocity has magnitude and direction.
Marks: 1
~~~

1. Confirm the correct Grade, Stream, Subject and Chapter.
2. Open **Import batch…** and paste the source.
3. Click **Parse MCQs**.
4. Review all parsed questions and their answer keys.
5. Correct any entry marked **needs_review**. Never assume an omitted or conflicting answer key is correct.
6. Click **Save ALL as Cloud Drafts**.
7. Each successfully saved question is a separate private draft associated with the selected lesson.

For 22 successfully parsed and saved questions, the expected result is 22 separate private draft records with separate IDs. This does not mean 22 questions have been published to students.

Use **Load private drafts** when reopening the MCQ manager to retrieve saved questions for the selected lesson.

### Will an MCQ be published to the website?

**No. Not through the current MCQ authoring workflow.**

- **Save Cloud Draft** saves one question privately.
- **Save ALL as Cloud Drafts** saves the imported questions privately, one record per question.
- **Preview** displays the question for review; it does not publish it.
- The MCQ manager's **Public publishing locked (security)** control is disabled.
- The main **Publish · Create GitHub PR** action does not override the MCQ manager's security lock.

The restriction protects answer keys. Public release requires a server-side answer-checking flow that has been implemented and tested. Until that work is complete and the workflow is explicitly enabled, newly authored MCQs remain private and are not visible to students.

Do not tell students that a newly saved MCQ batch is live. Verify publication status separately for any existing published questions.

## 8. What the main actions do

| Action | Meaning |
|---|---|
| **New item in this lesson** | Saves the current item as a separate draft and starts another item under the same lesson and resource type. |
| **Save Draft** | Saves the current lesson item on the local computer. It is not a website publication. |
| **Save to Cloud** | Saves a private working copy for later retrieval. It is not a website publication. |
| **Preview in website renderer** | Opens a preview of the current content in the website's rendering environment. |
| **Publish · Create GitHub PR** | Stages supported repository-backed content in a reviewable pull request. It does not merge or deploy it. |
| **Update in D1 (Admin)** | Updates an existing supported managed database record through an authorised admin workflow. It is not a general-purpose publish button. |
| **Existing CSIT Resources** | Opens the manager for existing CSIT records. It is not where a new course or lesson is registered. |
| **Save D1 Resource** | Saves an eligible existing D1 resource after its source and permissions have been checked. |
| **Prepare Static GitHub PR** | Prepares a reviewable GitHub pull request for an eligible repository-backed static record. |

### When does supported GitHub content become public?

For supported static/repository-backed content, the general process is:

1. Prepare the content and preview it.
2. Click **Publish · Create GitHub PR**.
3. Review the pull request and its exact changes.
4. Wait for required checks to pass.
5. Merge the pull request through the approved repository process.
6. Confirm that the deployment completed and verify the live page.

Creating a pull request alone does not make the content public. Do not use this path for a newly authored MCQ in the dedicated MCQ manager.

## 9. Media and attachments

The Studio supports educational media workflows such as images, diagrams, PDF, PPTX, DOCX and supported video resources. Follow the visible upload or media-library confirmation in the installed application.

Selecting a local file is not, by itself, proof that it was uploaded or published. Check the completed upload result and the final preview.

## 10. Final review checklist

Before staging supported content for publication, check:

- [ ] The correct Grade / Stream / Subject / Chapter or CSIT Semester / Course / Unit is selected.
- [ ] The resource type is correct.
- [ ] The question statement and answer are in the correct fields.
- [ ] Markdown headings, numbering and reading order are correct.
- [ ] LaTeX expressions, units and numerical values are accurate.
- [ ] Tables, diagrams, images and attachments are correct.
- [ ] MCQ options and answer keys have been reviewed.
- [ ] No item marked **needs_review** is being treated as verified.
- [ ] The preview shows the intended result.
- [ ] The publication route is appropriate for that content type.

---

**Remember:** select the lesson first, write in Markdown + LaTeX, save the item, preview it, and use only the publishing action that supports that resource type. Private drafts and previews are not public content.
