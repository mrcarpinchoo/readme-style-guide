# README Style Guide

A reusable writing and formatting reference for generating future README and technical documentation files that match this author's established style.

---

## 1. Writing Style

### Tone
Formal, technical, and instructional. The goal is precision over personality. Documentation reads like a reference manual, not a tutorial. No humor, no colloquialisms, no motivational framing.

### Level of Detail
High, but purposeful. Every step is explicit, every flag is explained, every file path is exact. Detail is limited to what is needed to execute the procedure — no background theory unless it directly informs a decision (e.g., why a partition type matters).

### Point of View
Second-person imperative throughout. Steps are commands directed at the reader. Descriptive sentences use third person. Never uses "I" or "we".

### Sentence Length
Short and declarative. Instructions are one-sentence lead-ins. Explanatory sentences are brief. Compound sentences are rare and only used when two facts are directly related.

### Vocabulary and Terminology
Precise and technical. Exact names for commands, flags, packages, file paths, and UI elements. Tools are referred to by their exact names (`apt`, `pacman`, `nmcli`, `systemctl`). Avoids synonyms for technical terms — uses the same word consistently throughout a document.

### How Concepts Are Introduced
A new procedure is introduced with a single sentence: `To <verb> <object>:` followed immediately by a numbered list of steps. No preamble or motivation is given unless a prerequisite condition must be stated first.

---

## 2. Structure

### Typical Section Order
1. Document title (`#`)
2. Official documentation reference (blockquote note at the top, if applicable)
3. Prerequisites (if any)
4. Installation or main procedure (`##` and `###` subsections)
5. Configuration or setup subsections
6. Verification step (often the last step of a procedure)
7. Additional procedures (connecting, usage, management)
8. Troubleshooting (only when a known, specific error exists)
9. References (optional, bulleted list of links at the very end)

### Required Sections
- Document title matching the guide's purpose exactly
- At least one `###`-level procedure section with numbered steps
- A verification or confirmation step at the end of install procedures

### Optional Sections
- Prerequisites (included when prior setup is needed)
- Troubleshooting (only for specific, known errors with concrete fixes)
- References (when multiple external sources were used)
- "Other Configuration" or "Managing X" for secondary commands after the primary flow

### Introductions
Documents open with the title and then immediately with a blockquote linking to the official documentation. There is no introductory paragraph explaining what the software is or why to use it.

### Conclusions
Documents end after the last functional step or the References section. No summary, no closing paragraph, no "next steps" section — unless linking to a companion guide via a blockquote note.

---

## 3. Markdown Conventions

### Heading Hierarchy
- `#`: Document title only. One per file.
- `##`: Major sections (e.g., `## Installation`, `## Prerequisites`, `## Troubleshooting`).
- `###`: Specific procedures within a section (e.g., `### Installing Using the apt Repository`).
- No `####` or deeper.

### Lists
- **Numbered lists**: All sequential procedures. Sub-steps are nested numbered lists indented with a tab.
- **Bullet lists**: Non-sequential items: options, commands with descriptions, prerequisites, reference links.
- Mixed nesting is used when a main step contains a sub-procedure (numbered list inside a numbered list).

### Tables
Used for structured data with clear column relationships, primarily partition layouts and configuration mappings. Standard GFM pipe table format with a header separator row.

```
| Column A | Column B | Column C |
|----------|----------|----------|
| value    | value    | value    |
```

### Code Blocks
Always fenced with triple backticks. Language identifier is always specified:
- `shell` — general shell commands (most common)
- `bash` — bash-specific scripts or commands
- `sh` — POSIX shell commands (Arch Linux context)
- `json`, `yaml`, `env`, `plaintext`, `powershell` — for config/script files

Code blocks inside numbered steps are indented (tab) to align under the step text.

Multi-line commands use backslash continuation and are indented for readability.

Inline comments within code blocks are used sparingly, only to flag non-obvious behavior or placeholder values that must be replaced.

### Inline Code
Backticks wrap: commands, flags and options, package names, file names, file paths, directory paths, environment variables, config keys, and any literal string the reader must type or recognize.

### Blockquotes
Reserved exclusively for notes, warnings, and tips. Never used for regular content.

- `> **Note**:` — supplementary information, alternatives, edge cases, cross-references.
- `> **Warning**:` — actions with destructive or irreversible consequences.
- `> **Tip**:` — optional but useful suggestions.

The label is always bold. These appear after a step, after a section heading, or at the top of a document to link to official docs.

### Horizontal Rules
Used sparingly to separate major logical sections in longer documents. Rendered as `---`.

### Links
Inline Markdown links: `[display text](url)` for external resources.
Internal cross-references use Obsidian wiki-link syntax: `[[filename|display text]]`.

### Images
Not used. No screenshots, diagrams, or image embeds appear in any document.

### Badges
Not used.

### Diagrams
Not used. Structured information is represented as tables or annotated code blocks, not Mermaid or ASCII diagrams.

---

## 4. Technical Documentation Style

### Installation Instructions
Follow this invariant pattern:
1. Blockquote referencing official documentation.
2. Prerequisites section (if required).
3. A `###` heading stating what is being installed and in what context (e.g., `### Installing X with Docker`).
4. Lead-in sentence: `To install X:`.
5. Numbered steps, each with a code block.
6. A verification step as the final numbered step or directly after.

Platform or environment context is stated in the section heading or a blockquote note, not in the body text.

### Prerequisites
Listed under a `### Prerequisites` heading or `## Prerequisites` section. Each prerequisite is a bullet point. If a prerequisite requires its own steps, those are nested numbered lists inside the bullet.

### Commands
Every command the user must run appears in a fenced code block — never bare in a sentence. After a complex command with multiple flags, each flag is explained as an indented bullet list immediately below the code block.

### Examples
Placeholder values in commands and configs are indicated by descriptive strings in ALL CAPS (e.g., `FILE_NAME`, `<username>`) or with inline comments. Expected output is shown in a plain code block labeled with `Expected output:` above it.

### Project Structure Presentation
Not a recurring pattern. When file organization matters, it is described inline within numbered steps rather than as a directory tree.

### Troubleshooting Sections
Only written for specific, reproducible errors with a known fix. Structure:
1. `### Error Title` heading naming the exact error or symptom.
2. Explanation of when/why it occurs (1–2 sentences).
3. The fix as a numbered list or code block.

No generic troubleshooting checklists.

---

## 5. Common Patterns

### Repeated Phrases and Wording
- `To <verb> <object>:` — universal lead-in before every numbered procedure.
- `> **Note**: The official documentation is available at [Name](url).` — standard opening blockquote.
- `> **Note**: See also [[file|Guide Name]].` — standard cross-reference pattern.
- `> **Note**: See [Resource](url) for further information.` — standard close for a section.
- `Verify that...` / `Verify the installation by...` — closing step in install procedures.

### Frequently Used Section Titles
- `## Installation` / `## Installation (Platform)`
- `## Installation with Docker`
- `## Prerequisites`
- `## Troubleshooting`
- `## References`
- `### Installing and Configuring X`
- `### Connecting to X`
- `### Setting Up X`
- `### Prerequisites`
- `### Other Configuration`

### Formatting Patterns
- Docker `run` commands split across lines with backslash continuation, each flag on its own indented line.
- Options for a command are explained as a flat bullet list after the code block, with each flag in inline code followed by a colon and a description.
- UI element names (menu items, button labels, dialog titles) appear in *italics*.
- Navigation paths use `>` as a separator: *Settings* > *SSH and GPG keys*.

### Documentation Habits
- Every document cites official documentation in a blockquote at or near the top.
- Internal related guides are cross-referenced with `> **Note**: See also [[...]]` at the top or bottom of the relevant section.
- Installation steps always end with a verification command (e.g., `docker ps`, `node --version`, `systemctl status`).
- Platform-specific variants of a command are presented as sub-bullets under a parent bullet (e.g., cURL vs. Wget, Linux vs. Windows).

---

## 6. Things to Avoid

- **No introductory paragraph** explaining what the software does or why it is useful.
- **No "Overview" or "About" sections** — the title is sufficient.
- **No summary or closing paragraph** at the end of a document.
- **No badges** (license, build status, version, etc.).
- **No screenshots or images** of any kind.
- **No Mermaid diagrams or ASCII art**.
- **No inline comments in code** beyond brief placeholder labels or non-obvious behavior flags.
- **No generic troubleshooting checklists** — only specific errors with known fixes.
- **No motivational framing** ("This powerful tool will help you...").
- **No colloquial language** ("pretty straightforward", "simply run", "just type").
- **No passive voice in instructions** — always imperative.
- **No redundant verification prose** after a code block (e.g., "If the command succeeds, you should see...") — only show the verification command itself.
- **No `####` headings or deeper** — max heading depth is `###`.
- **No footnotes**.

---

## 7. README Generation Instructions

Follow these instructions to generate a future README or technical guide in this author's style:

1. **Title**: Use `# <Tool Name> <Document Type>` as the only `#` heading. Match the exact name of the tool or technology being documented.

2. **Open with official docs**: If official documentation exists, add immediately after the title:
   `> **Note**: The official documentation is available at [Name](url).`

3. **Skip introductions**: Do not write a paragraph explaining what the tool is. Go directly to Prerequisites or Installation.

4. **Prerequisites**: If setup is required before the main procedure, add a `### Prerequisites` section with bullet points. If a prerequisite has steps, nest numbered lists inside the bullet.

5. **Procedure heading**: Name it after what it does and its context: `### Installing X on Ubuntu`, `### Configuring X in a Docker Container`. Never name it `### Steps` or `### How to`.

6. **Lead-in sentence**: Before every numbered list of steps, write exactly one sentence: `To <do something>:`. End with a colon.

7. **Steps**: Write numbered steps. Each step that requires a command must include a fenced code block with the correct language tag (`shell`, `bash`, `sh`, `json`, `yaml`, etc.). Keep each step to one action.

8. **Explain flags**: After a command with multiple flags, add a bullet list below the code block explaining each flag in inline code (e.g., `- `-d`: runs the container in detached mode.`).

9. **Notes**: Use `> **Note**:` blockquotes for edge cases, alternatives, caveats, and cross-references. Place them immediately after the relevant step or section — never in the middle of a list item.

10. **Verification**: End installation procedures with a step that verifies success using a command (e.g., `docker ps`, `systemctl status <service>`, `<tool> --version`).

11. **Cross-references**: When referencing a companion guide, use: `> **Note**: See [[filename|Display Name]] for further information.`

12. **Troubleshooting**: Only add a `## Troubleshooting` section if there is a specific known error to document. Include: the exact error message or symptom as the heading, 1–2 sentences explaining when it occurs, and the fix as a numbered list or code block.

13. **References**: If multiple external sources were used, add a `## References` section at the end with a bullet list of Markdown links.

14. **No extras**: Do not add badges, images, diagrams, introductory paragraphs, closing summaries, or any section not described above.
