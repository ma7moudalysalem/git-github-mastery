<div align="center">

<img src="back_cover.png" width="420" alt="Git & GitHub Mastery — Back Cover"/>

# Git & GitHub Mastery

### *Start from zero. Go as deep as you need. Never feel lost again.*



</div>

---

## Why This Book Exists

Every developer uses Git. Most developers are afraid of it.

They `git push --force` and hold their breath. They avoid `rebase` because something once went wrong. They treat `reflog` as a mythical recovery tool they've heard of but never used. And when a merge conflict appears, they call a senior.

**This book is written for that developer.**

It starts at the very beginning — *what is version control and why does it exist?* — and builds up one concept at a time, in depth, at a pace that lets every idea fully land before the next one begins. No skipping ahead. No "just trust this command for now." Every step is explained, every diagram earns its place.

By the time you reach the advanced chapters, you won't feel like you're learning advanced topics. You'll feel like the natural next step.

---

## How This Book Teaches

This is not a reference manual you skim. It is a **step-by-step journey** built on three principles:

**1. No concept is introduced before its foundation is solid.**
You learn what a commit *actually is* before you learn how to undo one. You understand what a branch *physically is* before you merge or rebase. Every chapter assumes only what the previous chapters have taught.

**2. Every concept is explained at two levels — what and why.**
Most tutorials tell you what to type. This book tells you what Git is actually doing when you type it — what changes in the `.git` folder, why the command is named that, what goes wrong if you misuse it, and how to recover.

**3. Depth increases gradually, never suddenly.**
Each chapter opens with the simplest version of a concept, then adds layers. By the end of a chapter you will have covered it completely — but you'll have arrived there one clear step at a time.

---

## Who Is This For?

| You are... | This book gives you... |
|---|---|
| A complete beginner — never used Git | A patient, zero-assumption start from the very first concept |
| Someone who copy-pastes Git commands | The understanding to know *why* they work and *when* to use them |
| A developer who "sort of knows" Git | The missing mental models that make everything finally click |
| A team lead or senior dev | Advanced patterns: Gitflow, trunk-based, monorepo strategies |
| A DevOps/platform engineer | GitHub Actions, GitLab CI, Bitbucket Pipelines, OIDC |

**Prerequisites:** You can open a terminal and run a command. That is genuinely all you need.

---

## 📬 Get the Book

A professional PDF with diagrams throughout, annotated code listings, tip/warning/concept boxes, a full command reference, and a 40+ term glossary.

[![Contact on LinkedIn](https://img.shields.io/badge/Request%20the%20PDF-LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/ma7moudalysalem)

> Reach out on LinkedIn with "Git Book" in the message — I respond to every request.

---

## What's Inside — 39 Chapters

<details>
<summary><strong>Part I — Version Control Foundations</strong></summary>

> Starts from scratch. Why version control was invented, how it evolved, and what makes Git different from everything before it.

| Chapter | What You'll Learn |
|---|---|
| 1. Why Version Control Exists | The problem VCS solves; centralised vs distributed; why Git won |
| 2. Git Internals: How It Really Works | The `.git` directory, 4 object types, SHA-1 addressing, refs and HEAD |
| 3. Installing & Configuring Git | Global/local config, aliases, credential helpers, your `~/.gitconfig` |

</details>

<details>
<summary><strong>Part II — Core Git Workflow</strong></summary>

> The daily workflow, built up one layer at a time. By the end of this part you'll understand every step of a normal working day with Git.

| Chapter | What You'll Learn |
|---|---|
| 4. The Three Areas | Working directory, staging area, repository — the mental model that makes everything else click |
| 5. Making Commits | Atomic commits, good messages, `git log` mastery |
| 6. Ignoring Files with `.gitignore` | Patterns, global ignore, accidentally tracked secrets and how to fix them |
| 7. Undoing Things | `restore`, `reset`, `revert`, `reflog` — your complete safety net explained step by step |

</details>

<details>
<summary><strong>Part III — Branching and Merging</strong></summary>

> Branches demystified. Each chapter builds on the last — you will not hit rebase before you fully own merge.

| Chapter | What You'll Learn |
|---|---|
| 8. Branches | What a branch physically is, detached HEAD, switching strategies |
| 9. Merging Branches | Fast-forward, three-way merge, conflict resolution without panic |
| 10. Rebasing: A Cleaner History | Basic rebase, interactive rebase (`-i`), the golden rule, when to use each |
| 11. Stashing: Saving Work in Progress | `git stash`, partial stashes, stash branches |

</details>

<details>
<summary><strong>Part IV — Working with GitHub</strong></summary>

> From local Git to remote collaboration. Pull requests, issues, forks, and your first CI/CD pipeline.

| Chapter | What You'll Learn |
|---|---|
| 12. Remotes: Connecting to the World | `fetch`, `pull`, `push`, upstream tracking, remote pruning |
| 13. GitHub: Features and Workflow | PRs, Issues, Forks, protected branches, GitHub Actions intro |

</details>

<details>
<summary><strong>Part V — Advanced Git</strong></summary>

> Every advanced tool the book covers — professional workflows, platform integrations, automation, and the internals that make you truly dangerous with Git.

| Chapter | What You'll Learn |
|---|---|
| 14. Tags: Marking Important Points | Lightweight vs annotated, semantic versioning, pushing tags |
| 15. Cherry-Pick and Advanced History Tools | Surgical commit selection, `bisect`, `blame`, advanced `log` queries |
| 16. Git Workflows for Teams | GitHub Flow, Gitflow, Trunk-Based Development — trade-offs explained |
| 17. Git Best Practices and Tips | Commit message conventions, PR etiquette, branch naming |
| 18. Submodules and Monorepos | When and how to use them; common pitfalls |
| 19. Troubleshooting Common Git Problems | Common errors decoded, recovery scenarios |
| 20. Complete Git Command Reference | Every command organised by workflow stage |
| 21. Authentication: SSH Keys and HTTPS | PAT setup, SSH keygen, managing multiple GitHub accounts |
| 22. Git Hooks: Automating Your Workflow | pre-commit, commit-msg, pre-push; the pre-commit framework |
| 23. Git Large File Storage (LFS) | Large file storage, pointers, migration from regular tracking |
| 24. Git Worktrees: Multiple Checkouts at Once | Multiple checkouts, one `.git` — parallel branch work |
| 25. Signing Commits with GPG | Verified commits, signing keys, GitHub signature display |
| 26. Revision Selection: Referring to Commits | `HEAD~3`, `..`, `...`, `@{upstream}`, `@{-1}` and more |
| 27. `git clean`: Removing Untracked Files | Removing untracked files safely |
| 28. Rerere: Reuse Recorded Resolution | Record and reuse conflict resolutions automatically |
| 29. Advanced Merging Techniques | `ours`/`theirs` strategies, whitespace options, squash comparison |
| 30. Git Attributes: Per-File Settings | `.gitattributes`, line endings, binary diff drivers, export-ignore |
| 31. Packfiles and Repository Maintenance | `git gc`, `prune`, `fsck`, `bundle` — keeping repos healthy |
| 32. GitHub CLI (`gh`): Working from the Terminal | PRs, issues, releases, workflow runs — all from the terminal |
| 33. GitLab and Bitbucket: GitHub Alternatives | Platform comparison, GitLab CI basics, Bitbucket Pipelines |
| 34. Conventional Commits and Semantic Release | Commit spec, `semantic-release`, automated changelogs |
| 35. Git in IDEs and GUI Tools | VS Code, GitKraken, SourceTree — when to use them |
| 36. Migrating from SVN to Git | `git-svn`, author mapping, branch restructuring |
| 37. GitHub Actions: Advanced CI/CD | Matrix builds, caching, reusable workflows, environments, OIDC |
| 38. A Complete Real-World Git Workflow | Onboarding a new repo → feature → PR → merge → release, end-to-end |
| 39. Glossary | 40+ Git & GitHub terms defined plainly |

</details>

---

## About the Author

**Mahmoud Salem** is a Software & Data Engineer and Academic Instructor based in Cairo, Egypt, with a rigorous background in Applied Mathematics and Physics.

That foundation matters. A rigorous mathematical background changes how you approach engineering — you don't memorise tools, you derive understanding from first principles. You see the system before you see the syntax. You ask *why* before you ask *how*. Every concept in this book is built that way: from the ground up, with no gaps, no hand-waving, and no "just trust this for now."

Mahmoud has applied that same first-principles discipline across production systems and large-scale data engineering — working across the full spectrum from backend services to data pipelines, clean architecture, and infrastructure — always with an eagle-eye view of the whole system, not just the piece in front of him.

Beyond building systems, Mahmoud has mentored **300+ students** across university courses, the Egyptian DEPI Microsoft Data Engineering track, and private coaching — teaching Data Structures & Algorithms, Operating Systems, Programming Paradigms, and Software Engineering. Students consistently describe his teaching as the first time a difficult concept finally *made sense* — because he refuses to move forward until the foundation is solid.

- **LinkedIn:** [linkedin.com/in/ma7moudalysalem](https://linkedin.com/in/ma7moudalysalem)
- **GitHub:** [github.com/ma7moudalysalem](https://github.com/ma7moudalysalem)

---

## Feedback, Suggestions & Contributions

Found a mistake? Have a topic you wish was covered? Something in the book was unclear?

**[Open an Issue](https://github.com/ma7moudalysalem/git-github-mastery/issues/new/choose)** — every message is read.

You can use issues for:
- Corrections (typos, command errors, outdated syntax)
- Content suggestions (missing topics, deeper dives)
- Improvement ideas (diagrams, examples, exercises)
- Questions about the book's content

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## Help Others Find This

If this book helped you, consider:

- ⭐ **Starring this repo** — it helps other developers discover it
- Sharing on [LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https://github.com/ma7moudalysalem/git-github-mastery) or [X/Twitter](https://twitter.com/intent/tweet?text=Just+found+this+Git+%26+GitHub+book+by+%40ma7moudalysalem+%E2%80%94+starts+from+zero+and+goes+deep+into+every+concept.+Check+it+out%3A+https%3A%2F%2Fgithub.com%2Fma7moudalysalem%2Fgit-github-mastery)
- Recommending it to a colleague who's still afraid of `git rebase`

Every star means one more developer learns Git properly.

---

## License

The cover image and book content are © Mahmoud Salem, 2026.
This repository (README and assets) is licensed under [CC BY-NC 4.0](LICENSE) — share with attribution, not for commercial use.

---

<div align="center">
<sub>2026 Edition</sub>
</div>
