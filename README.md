<h1 align="center">Plandex - Terminal Coding Agent on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Plandex, multi-step coding tasks, sandboxed execution, diff review, Windows terminal agent</i></p>

<p align="center"><img src="./assets/cover.png" alt="Plandex on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Click to Install</h2>

<p align="center">
  <a href="https://cuongb79.github.io/plandex/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer at a small logistics startup, on Windows for six years, who has used Plandex for about fourteen months. Most of the work is planned refactors, small API changes, and the unglamorous glue code nobody wants to write by hand.

## Opening question

> Q: What does a normal day with Plandex actually look like?

Most mornings start with a task loaded into plan mode from the terminal. The developer reads the plan, trims it, then lets Plandex work through the steps in the sandbox. The diff viewer is what gets checked first, file by file, before anything touches the working tree. That review habit is the whole day.

## On the workflow

> Q: How do you start a project in Plandex?
​
> Q: Plandex plan mode is where the plan lives. A short task description goes in, and the tool breaks it into steps that can be edited before any code is written. The engineer usually deletes one or two overreach steps and adds a test step at the end. Starting with a tight plan saves rework later.

> Q: What happens in the middle of a long session?

> Q: Context gets the most attention. Files are loaded with the context command, and the context picker is used to drop anything stale. When a step misbehaves, the sandbox log is opened instead of running commands directly on the machine. Resetting a bad branch of the plan costs nothing.

> Q: How do you finish and deliver the work?

> Q: The diff review is the finish line. Each file's changes are checked in the diff viewer, then applied for real or discarded. What gets applied lands as a normal commit, so the engineer's own commit message and Git habits still apply. Nothing is delivered without that pass.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Plan mode | worth learning early |
| Sandbox | best kept at defaults |
| Context files | prune aggressively |
| Auto-apply | overrated, review first |
| Long tasks | break them up |

## Closing question
​
> Q: What would you tell someone starting with Plandex today?

> Q: Adopt a review-first habit from day one. Keep the diff viewer in the loop for every task, even the tiny ones, and never let auto-apply skip it. That single habit is what separates a useful session from a messy working tree around step ten.

## Notes

Plandex is an open source project; its name and any related marks belong to their respective owners. This page is an independent write-up about the tool and is not affiliated with or endorsed by the project.

<!-- m:c1b0fb0b26 -->

