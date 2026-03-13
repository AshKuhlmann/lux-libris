# Contributing to Lux Libris

This guide explains how to add, update, and modify pages on the Lux Libris website step by step.

## Table of Contents

1. [How the Site Works](#how-the-site-works)
2. [Local Setup](#local-setup)
3. [Adding a New Page](#adding-a-new-page)
4. [Updating an Existing Page](#updating-an-existing-page)
5. [Adding a New Chapter (Section)](#adding-a-new-chapter-section)
6. [Adding a New Subject](#adding-a-new-subject)
7. [Writing Content](#writing-content)
8. [Previewing Changes Locally](#previewing-changes-locally)
9. [Publishing Changes](#publishing-changes)
10. [Troubleshooting](#troubleshooting)

---

## How the Site Works

Lux Libris uses **MkDocs** with the **Material** theme. Here's the key idea:

- All website content lives in the `docs/` folder as **Markdown files** (`.md`).
- The site structure and navigation are defined in `mkdocs.yml` at the project root.
- When you push to the `main` branch, a GitHub Action automatically builds the Markdown into a static website and deploys it to GitHub Pages.

**You never edit HTML directly.** You write Markdown, and MkDocs handles the rest.

### Project Structure

```
lux-libris/
├── mkdocs.yml                  # Site config — theme, nav, extensions
├── requirements.txt            # Python dependencies for building
├── contributing/               # This folder — NOT on the website
│   └── README.md
├── docs/                       # ALL website content goes here
│   ├── index.md                # Homepage
│   ├── javascripts/            # JS assets (e.g., MathJax config)
│   └── biotechnology/          # Subject folder
│       ├── index.md            # Subject landing page
│       ├── sequence-analysis/
│       │   └── index.md        # Chapter page
│       ├── molecular-biology/
│       │   └── index.md
│       └── ...
└── .github/
    └── workflows/
        └── deploy.yml          # Auto-deploy action
```

---

## Local Setup

### Prerequisites

- Python 3.8+
- pip
- Git

### Install Dependencies

```bash
# Clone the repo
git clone https://github.com/AshKuhlmann/lux-libris.git
cd lux-libris

# (Optional) Create a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install MkDocs and the Material theme
pip install -r requirements.txt
```

### Run the Local Dev Server

```bash
mkdocs serve
```

Open http://localhost:8000 in your browser. The site auto-reloads when you save changes.

---

## Adding a New Page

### Step 1: Create the Markdown File

Create a new `.md` file inside the appropriate `docs/` subfolder.

**Example:** Adding a "PCR and Cloning" page to the Molecular Biology chapter:

```bash
# Create the file
touch docs/biotechnology/molecular-biology/pcr-and-cloning.md
```

### Step 2: Write the Content

Open the file and write your content in Markdown. See [Writing Content](#writing-content) for formatting guidelines.

```markdown
# PCR and Cloning

Polymerase Chain Reaction (PCR) is a technique used to amplify
a specific segment of DNA...

## How PCR Works

...

## Worked Exercises

### Exercise 1: Primer Design

!!! question "Problem"
    Design forward and reverse primers for the following sequence...

??? success "Solution"
    Step-by-step solution here...
```

### Step 3: Add the Page to Navigation

Open `mkdocs.yml` and add your new page under the appropriate section in the `nav:` block:

```yaml
nav:
  - Home: index.md
  - Biotechnology:
      - biotechnology/index.md
      - Molecular Biology:
          - biotechnology/molecular-biology/index.md
          - PCR and Cloning: biotechnology/molecular-biology/pcr-and-cloning.md  # ADD THIS
```

**Important:** The path is relative to the `docs/` folder. Indentation matters — use spaces, not tabs.

### Step 4: Preview and Push

```bash
# Preview locally
mkdocs serve

# If it looks good, commit and push
git add docs/biotechnology/molecular-biology/pcr-and-cloning.md mkdocs.yml
git commit -m "Add PCR and cloning page to molecular biology"
git push
```

The site will auto-deploy within a couple of minutes.

---

## Updating an Existing Page

1. **Find the file.** All pages live under `docs/`. The URL path matches the file path:
   - `ashkuhlmann.github.io/lux-libris/biotechnology/sequence-analysis/`
   - → `docs/biotechnology/sequence-analysis/index.md`

2. **Edit the Markdown file.** Make your changes.

3. **Preview locally** with `mkdocs serve`.

4. **Commit and push:**

```bash
git add docs/path/to/file.md
git commit -m "Update sequence analysis: add exercise on Hamming distance"
git push
```

That's it. No need to touch `mkdocs.yml` unless you're changing the page title in the nav.

---

## Adding a New Chapter (Section)

A "chapter" is a subfolder inside a subject folder. Example: adding an "Epigenetics" chapter to Biotechnology.

### Step 1: Create the Folder and Index Page

```bash
mkdir docs/biotechnology/epigenetics
touch docs/biotechnology/epigenetics/index.md
```

### Step 2: Write the Chapter Landing Page

```markdown
# Epigenetics

This chapter covers epigenetic mechanisms and their computational analysis...

## Topics

- DNA methylation
- Histone modifications
- Chromatin remodeling
- Epigenetic data analysis with Python

---

*This chapter is under construction.*
```

### Step 3: Update `mkdocs.yml`

Add the new chapter to the nav:

```yaml
nav:
  - Biotechnology:
      - biotechnology/index.md
      - Sequence Analysis:
          - biotechnology/sequence-analysis/index.md
      - Epigenetics:                                          # ADD THIS BLOCK
          - biotechnology/epigenetics/index.md                # ADD THIS
      # ... other chapters
```

### Step 4: Update the Subject Index

Edit `docs/biotechnology/index.md` to include the new chapter in the table:

```markdown
| [Epigenetics](epigenetics/index.md) | DNA methylation, histone modifications, and chromatin remodeling |
```

### Step 5: Preview, Commit, Push

```bash
mkdocs serve
git add docs/biotechnology/epigenetics/ mkdocs.yml docs/biotechnology/index.md
git commit -m "Add epigenetics chapter to biotechnology"
git push
```

---

## Adding a New Subject

A "subject" is a top-level section (like Biotechnology). Example: adding "Computer Science."

### Step 1: Create the Subject Folder

```bash
mkdir -p docs/computer-science
touch docs/computer-science/index.md
```

### Step 2: Write the Subject Landing Page

Write an overview similar to `docs/biotechnology/index.md` — list the chapters, prerequisites, and recommended textbooks.

### Step 3: Update `mkdocs.yml`

Add the subject to the top-level nav:

```yaml
nav:
  - Home: index.md
  - Biotechnology:
      - biotechnology/index.md
      - ...
  - Computer Science:                              # ADD THIS BLOCK
      - computer-science/index.md
```

### Step 4: Update the Homepage

Edit `docs/index.md` to list the new subject:

```markdown
### [Computer Science](computer-science/index.md)

Data structures, algorithms, operating systems, and networking...
```

### Step 5: Preview, Commit, Push

```bash
mkdocs serve
git add docs/computer-science/ mkdocs.yml docs/index.md
git commit -m "Add computer science subject"
git push
```

---

## Writing Content

### Page Template

Every content page should follow this general structure:

```markdown
# Page Title

Brief introduction to the topic (1-2 paragraphs).

---

## Concept / Theory

Explanation with math, diagrams, etc.

## Implementation

Working Python code with explanations.

## Worked Exercises

### Exercise 1: Title

!!! question "Problem"
    Problem statement here.

??? success "Solution"
    Step-by-step solution with code.

## Practice Problems

!!! abstract "Problems"
    1. Problem one...
    2. Problem two...

---

## References

- Author, *Book Title*, Chapter X
```

### Markdown Features Available

**Code blocks with syntax highlighting:**

````markdown
```python
def hello():
    print("Hello, world!")
```
````

**Math (LaTeX) — inline and display:**

```markdown
Inline: \( E = mc^2 \)

Display:
\[
\sum_{i=1}^{n} x_i = x_1 + x_2 + \cdots + x_n
\]
```

**Admonitions (callout boxes):**

```markdown
!!! note "Title"
    This is a note box.

!!! warning "Title"
    This is a warning box.

!!! question "Problem"
    Use this for exercise problem statements.

??? success "Solution"
    Use this for collapsible solutions (click to expand).
```

**Mermaid diagrams:**

````markdown
```mermaid
graph LR
    A[DNA] --> B[mRNA]
    B --> C[Protein]
```
````

**Tabbed content:**

```markdown
=== "Python"

    ```python
    print("Hello")
    ```

=== "R"

    ```r
    cat("Hello")
    ```
```

**Tables:**

```markdown
| Column 1 | Column 2 |
|----------|----------|
| Cell     | Cell     |
```

---

## Previewing Changes Locally

```bash
# Start the dev server (auto-reloads on save)
mkdocs serve

# Build the site without serving (outputs to site/ folder)
mkdocs build
```

The local preview at http://localhost:8000 is identical to what will be deployed.

---

## Publishing Changes

Publishing is automatic. When you push to the `main` branch:

1. GitHub Actions runs the `deploy.yml` workflow.
2. MkDocs builds the site from `docs/`.
3. The built HTML is pushed to the `gh-pages` branch.
4. GitHub Pages serves it at `ashkuhlmann.github.io/lux-libris/`.

**To check deployment status:**

```bash
gh run list --limit 3
```

Deployments typically take 1-2 minutes.

---

## Troubleshooting

### "Page not showing up on the site"

- Make sure the page is listed in `mkdocs.yml` under `nav:`.
- Make sure the file path in `nav:` is correct and relative to `docs/`.
- Check that the file has a `.md` extension.

### "mkdocs serve fails"

- Check `mkdocs.yml` for YAML syntax errors (indentation, colons, etc.).
- Make sure all files referenced in `nav:` actually exist.
- Run `pip install -r requirements.txt` to ensure dependencies are installed.

### "GitHub Action failed"

- Check the action logs: `gh run view --log`
- Common causes: YAML syntax error in `mkdocs.yml`, missing files referenced in nav.

### "Math isn't rendering"

- Use `\(` and `\)` for inline math (not `$`).
- Use `\[` and `\]` for display math (not `$$`).
- Make sure `docs/javascripts/mathjax.js` exists.
