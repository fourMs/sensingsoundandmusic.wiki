# How the book is written

The book is not the work of one author at one desk. It is the lecture notes of a running course, revised after every teaching week, and since 2025 it has been written in a loop between several people and several AI agents. This page describes that loop, because the way the text was made explains some of its properties: why every figure is generated from code, why the prose follows a fixed style, and why the repository history is what it is.

## The people

The course has been taught by Alexander Refsum Jensenius with colleagues who have contributed material over the years (named in the repository README). The chapters started as lecture notes and slides from those courses, and the students shape them still: what was unclear in assignments and exams is read, anonymously and as counts rather than names, and fed back into the chapters and into the tips chapter. Colleagues and students have also sent pull requests, for a new app, a figure, a link.

## The agents

Several coding agents have worked on the repository: Claude in Claude Code (the largest share), Cursor, and GitHub's Copilot coding agent, which opened pull requests for the PDF export and a chapter draft. Other models were used outside the repository for reading, summarising and checking. Agent work is recorded in the commit trailers, so that the history says who did what:

| Measured from the repository on 2026-11-08 | |
|---|---|
| Commits since the first on 2025-09-06 | 498 |
| Commits with a Claude co-author trailer | 160 |
| Commits with a Cursor co-author trailer | 47 |
| Commits by the Copilot coding agent | 10 |
| Pull requests merged from other people | 5 |
| Releases | v1.0.0 to v2.0.0 |
| Chapters (notebooks), web apps, references | 14, 34, 189 |

An agent never publishes on its own. It builds, checks and commits locally; pushing, releasing and anything else irreversible waits for the teacher's word.

## The loop

A typical iteration runs like this. The teacher reads a chapter, in the browser or in the notebook, and writes a short instruction: a term to explain, a figure that is too tall, a section to turn from a list into prose, a claim to check against an earlier chapter. The agent makes the change, re-executes the notebook, builds the book, greps the build for warnings, and reports what it did, what it verified and what it left. The teacher reads the result and edits by hand, and those edits are themselves read: a private style guide records what the teacher changes when he edits, and the next pass applies it before he has to.

Larger passes are run over the whole book at once: a readability pass with the metrics script (words, sentence length, LIX per section), a sweep for words and constructions the style excludes, a cross-reference check that every promise one chapter makes about another is kept, a dash and spelling audit, and a glossary check that every headword occurs in a chapter. Each is a measurement that can fail, not an impression. Where a figure or a number is in the text, a script made it; the numbers that describe a generated clip or an analysis are printed by the cell, not typed.

Some material needs tools beyond the notebook: source separation and music generation run on a laptop GPU in a separate environment, the EEG demonstrations run on a headband, the notation goes through LilyPond. The agent writes those scripts, runs them as logged background jobs, and documents them (see [[Generated audio examples]] and [[Notebook conventions]]), so that the next person or agent can rerun them rather than rediscover them.

## What the loop leaves behind

Outside this public repository, the course folder keeps a handover document, a to-do list, a dated log of every session and the style guide; the agent updates them at the end of each session. The log is where the history lives, so that the book itself can be free of it. Inside the repository, the conventions that make the loop work are the ones this wiki documents: committed outputs, hidden and self-contained code, one scale across compared figures, clips kept small, and a build that must come back clean before anything is committed.

The result is a text that has been read many times by people who teach from it and many times by agents that check it, and that changes a little after every week of teaching.
