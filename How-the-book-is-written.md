# How the book is written

This book is an example of multi-human–multi-machine co-creation. It started as a collection of lecture notes from many years of teaching similar topics. These were fed into an agentic AI system that combined them into one coherent document in the summer of 2025. Then, throughout autumn 2025, one or more humans revised each chapter based on questions in class and student feedback. At the end of the semester, multiple agents suggested further edits to bind the various chapters together, based on what the teachers saw students struggling with in the exam.

During summer 2026, several different agents revised the text again and were asked to review the content based on reading levels and background. A number of standalone web apps were generated based on old code in Max, PD, and SuperCollider. During teaching in autumn 2026, humans revised each chapter again based on questions in class and student feedback.

Over several years, the text has undergone hundreds of edits, describing the co-creation by humans and machines. Humans have checked the content and suggested edits; the agents have implemented various changes and checked for consistency. It has proven very fruitful. The end product is much better than any one person could have made alone, and it has resulted in a stronger teaching resource for students.  

## The people

The course has been taught by Alexander Refsum Jensenius with colleagues who have contributed material over the years (named in the repository README). The chapters started as lecture notes and slides from those courses, and students have contributed by asking questions and commenting on unclear things. Colleagues and students have also sent pull requests for a new app, a figure, and a link.

## The agents

Several coding agents have worked on the repository: Claude Code, Cursor, and GitHub's Copilot coding agent. NotebookLM, Gemini, and other models were used outside the repository to read, summarise, and check. Agent work is recorded in the commit trailers, so that the history says who did what:

| Measured from the repository on 2026-11-08 | |
|---|---|
| Commits since the first on 2025-09-06 | 498 |
| Commits with a Claude co-author trailer | 160 |
| Commits with a Cursor co-author trailer | 47 |
| Commits by the Copilot coding agent | 10 |
| Pull requests merged from other people | 5 |
| Releases | v1.0.0 to v2.0.0 |
| Chapters (notebooks), web apps, references | 14, 34, 189 |

An agent never publishes on its own. It builds, checks, and commits locally; pushing, releasing, and anything else irreversible waits for the teacher's word.

## The loop

A typical iteration runs like this. The teacher reads a chapter, in the browser or in the notebook, and writes a short instruction: a term to explain, a figure that is too tall, a section to turn from a list into prose, a claim to check against an earlier chapter. The agent makes the change, re-executes the notebook, builds the book, greps the build for warnings, and reports what it did, what it verified and what it left. The teacher reads the result and edits by hand, and those edits are themselves read: a private style guide records what the teacher changes when he edits, and the next pass applies it before he has to.

Larger passes are run over the whole book at once: a readability pass with the metrics script (words, sentence length, LIX per section), a sweep for words and constructions the style excludes, a cross-reference check that every promise one chapter makes about another is kept, a dash and spelling audit, and a glossary check that every headword occurs in a chapter. Each is a measurable check, not an impression. Where a figure or a number is in the text, a script made it; the numbers that describe a generated clip or an analysis are printed by the cell, not typed.

Some material needs tools beyond the notebook: source separation and music generation run on a laptop GPU in a separate environment, the EEG demonstrations run on a headband, the notation goes through LilyPond. The agent writes those scripts, runs them as logged background jobs, and documents them (see [[Generated audio examples]] and [[Notebook conventions]]), so that the next person or agent can rerun them rather than rediscover them.

## What the loop leaves behind

Outside this public repository, the course folder keeps a handover document, a to-do list, a dated log of every session and the style guide; the agent updates them at the end of each session. The log holds the history, so the book itself can stay free of it. Inside the repository, this wiki documents the conventions that make the loop work: committed outputs, hidden and self-contained code, one scale across compared figures, clips kept small, and a build that must come back clean before anything is committed.

The result is a text that people who teach from it have read many times, and that agents who check it have read many times, and that changes a little after every week of teaching.
