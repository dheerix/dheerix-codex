# Dheerix Codex Editorial Guide

**Version:** 1.0

> This document defines how every page in the Dheerix Codex is written, reviewed, and published.

## Our Mission

We are not building notes.

We are building an engineering knowledge system.

The goal is not to finish chapters. The goal is to create pages that engineers revisit for years.

## The Four Learning Layers

Every topic produces four artifacts.

### Layer 1 — Codex

**Purpose:** Deep understanding.

**Contains:**

- intuition
- history
- theory
- production examples
- trade-offs
- architecture
- engineering communication

**Question answered:**

> **Do I truly understand this?**

### Layer 2 — Engineering Notebook

**Purpose:** Fast recall.

**Audience:** Future me.

**Rules:**

- keywords
- arrows
- diagrams
- no paragraphs
- handwritten friendly
- one glance should trigger the entire concept

**Question answered:**

> **Can I remember this instantly?**

### Layer 3 — Pocket Codex

**Purpose:** Quick revision.

**Maximum length:** 1–2 pages.

**Contains:**

- definitions
- comparisons
- complexity
- interview bullets
- memory tricks

**Question answered:**

> **Can I revise this in two minutes?**

### Layer 4 — Whiteboard Session

**Purpose:** Teach.

Imagine explaining the topic to:

- a junior engineer
- your team
- an interviewer

**Question answered:**

> **Can I explain this clearly?**

## Writing Philosophy

Every page must answer four questions:

1. Why does this exist?
2. How does it work?
3. Where is it used in production?
4. What happens if I misuse it?

If a page misses one of these, it is not complete.

## Notebook Philosophy

The notebook is **not** a condensed chapter. It is a **memory map**.

### Good Notebook

```text
HashMap

Why?
→ O(1) lookup

Works
Key → Hash → Bucket

Problems
Collision

Collision Handling
→ Chaining
→ Open Addressing

Production
Caches
Indexes
Sessions

Remember
Fast because of direct addressing.
```

### Bad Notebook

```text
A HashMap is a data structure that stores key-value pairs...
```

That is a book, not a notebook.

## The Ten Editorial Reviews

Every page must pass all ten reviews before it is considered complete.

### Review 1 — Accuracy

Is the page technically correct?

### Review 2 — Intuition

Can a beginner understand why the concept exists?

### Review 3 — Engineering

Would an experienced engineer say, “Yes, that is exactly how it works”?

### Review 4 — Production

Does the page connect the concept to real production systems and technologies, such as Google, Amazon, Netflix, Openlane, Kubernetes, Kafka, or Redis?

### Review 5 — System Design

Does the page explain how the concept influences architecture?

### Review 6 — Interview

Does the page help someone answer an interview question?

### Review 7 — Communication

Can the concept be explained clearly in 60 seconds?

### Review 8 — Visual

Does the diagram teach more than the surrounding text?

### Review 9 — Historical

Does the page explain why the concept was invented and what problem existed before it?

### Review 10 — Timelessness

Will the page still be useful in 2035?

If not, rewrite it.

## The Voice of the Codex

The Codex should never sound like Wikipedia or lecture notes.

It should feel like:

> **You are sitting beside a Principal Engineer at a whiteboard.**

Sometimes they draw. Sometimes they tell a story. Sometimes they challenge you. Sometimes they ask questions instead of giving answers.

Learning should be active.

## The Dheerix Standard

We do not optimize for page count.

We optimize for clarity.

If one diagram teaches more than two pages of text, the diagram wins.

If one analogy makes a concept unforgettable, the analogy stays.

We actively improve earlier pages when we discover:

- a better analogy
- a clearer diagram
- a stronger production example
- a more memorable explanation

High-quality engineering documentation evolves.

## Repository Workflow

```text
Research
      ↓
Discussion
      ↓
Codex Page
      ↓
Engineering Notebook
      ↓
Pocket Codex
      ↓
Whiteboard Session
      ↓
Editorial Review
      ↓
Publish
```

## Chapter Workflow

### Phase A — Discovery

Before writing, ask:

- Why does this concept exist?
- What problem did it solve?
- What misconceptions do people have?
- What is the best analogy?
- Where have we seen it in real systems, such as Guardlane or Openlane?

### Phase B — Authoring

Produce all four learning artifacts:

1. Codex page
2. Engineering notebook
3. Pocket Codex
4. Whiteboard session outline

### Phase C — Editorial Review

Evaluate every artifact against the Dheerix Standard before publishing.

## Page Footer

Every page carries a footer using its current volume, title, and version:

```text
──────────────────────────────────────────────
📘 Dheerix Codex
Volume 01 • Programming Foundations
Version 0.1

Understand deeply.
Explain simply.
Build confidently.
──────────────────────────────────────────────
```

The footer version must match the page lifecycle. Drafts begin at `0.1`; a page becomes `1.0` only after it passes all ten editorial reviews.

## Motto

> **Read deeply.**
>
> **Recall visually.**
>
> **Explain confidently.**
>
> **Build professionally.**

## Publishing Principle

Every merge should feel like publishing a high-quality engineering article, not simply adding another note.
