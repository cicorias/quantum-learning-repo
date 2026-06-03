# Contributing

Thanks for considering a contribution. This repo is a personal learning
plan, but corrections, dead-link fixes, and pedagogical improvements are
welcome.

## What's in scope

- **Corrections** to technical content (Qiskit API drift, PQC standard
  updates, broken arXiv IDs, etc.)
- **Dead-link fixes** and updated URLs
- **Clarifications** in lesson prose where something is ambiguous or wrong
- **Additional drills / exercises** that fit the existing week structure
- **New cert tracks** (e.g. AWS Braket, Azure Quantum) as parallel docs

## What's out of scope

- Wholesale curriculum re-sequencing (open an issue to discuss first)
- Vendor advocacy or marketing content
- Career advice — this repo is technical only, by design
- Solutions to lab exercises (learners should solve them themselves)

## Workflow

1. Open an issue describing the change before a large PR.
2. Fork → branch → PR against `main`.
3. Keep PRs focused: one logical change per PR.
4. Run a markdown linter (`markdownlint-cli2`) before submitting.
5. For technical claims, cite a primary source (IBM/NIST/arXiv/vendor doc),
   not a blog.

## Style

- **Markdown:** GitHub-flavored. Hard-wrap at ~100 chars where practical.
- **Code blocks:** specify the language (` ```python `, ` ```bash `).
- **Headings:** sentence case, single `#` per file for the title.
- **Links:** prefer permalinks (arXiv abs URLs, versioned doc URLs).
- **Tone:** terse, expert-reader. No filler, no marketing voice.

## Tech accuracy bar

If you change a code snippet, it must run against the stack pinned in
`docs/00-curriculum.md` Week 0 (Qiskit 2.x, PennyLane current, liboqs
0.14.x + oqs-provider 0.10.x + OpenSSL 3.5). Note the version you tested
against in the PR description.

## Licensing

By contributing, you agree your contribution is licensed under CC BY-SA
4.0 (the repo license). Code snippets you contribute are additionally
available under MIT at your option — note this in the PR if you intend
the dual license.
