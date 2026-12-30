---
name: code-review
description: "Review pull requests and diffs in hf-practices — the five preserved iOS practice apps in manual-reference-counted Objective-C — against the rios0rios0/guide standards, with extra weight on retain/release balance, per-project isolation, and plist and Core Data persistence. Use when reviewing a PR, a branch, or staged changes here."
---

# Code review — `hf-practices`

`hf-practices` holds five self-contained learning apps — DrinkMixer, Hello World, InstaTwit, iBountyHunter, iDecide — each with its own `.xcodeproj`. They are preserved teaching material in pre-ARC Objective-C, so the review protects the record and the memory-management correctness.

## When to use this skill

Use it whenever you are asked to review a pull request, a diff, a branch, or staged changes
in this repository — and before opening a pull request of your own, as a self-check. It is a
**review** skill: it produces findings, not commits.

## Source of truth

The canonical engineering standards live in the
**[rios0rios0/guide wiki](https://github.com/rios0rios0/guide/wiki)**. This file is a
repo-tailored index into that guide plus the rules that only apply here. Precedence, highest
first:

1. This repository's `AGENTS.md`, `.github/copilot-instructions.md`, and `CONTRIBUTING.md` —
   they describe *this* codebase and its load-bearing invariants.
2. The **rios0rios0/guide** wiki — the shared standard.
3. General language idiom.

When the guide and a general convention disagree, the guide wins. When this file and the
guide disagree, the guide wins and this file should be corrected in the same pull request.

### Guide pages that apply here

| Topic | Page |
|-------|------|
| Git Flow — branches, commits, SemVer, breaking changes | [Git-Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) |
| Documentation & Change Control — changelog and docs discipline | [Documentation-&-Change-Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) |
| CHANGELOG Formatting — capitalisation and backticks | [CHANGELOG-Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting) |
| Security — OWASP checklist, secret hygiene, SAST | [Security](https://github.com/rios0rios0/guide/wiki/Security) |
| CI & CD — pipeline stages and the local quality gates | [CI-&-CD](https://github.com/rios0rios0/guide/wiki/CI-&-CD) |
| Code Style — baseline naming and the operations vocabulary | [Code-Style](https://github.com/rios0rios0/guide/wiki/Code-Style) |

## How to run the review

1. **Establish the range.** Resolve the default branch with
   `git symbolic-ref refs/remotes/origin/HEAD` (strip `refs/remotes/origin/`; fall back to `main`),
   then read the diff with `git diff <default>...HEAD` and the file list with
   `git diff <default>...HEAD --name-only`.
2. **Read whole files, not just hunks.** A hunk cannot show an unbalanced `retain`, a property
   `dealloc` never releases, or an outlet that no longer matches its XIB. Open every changed
   file in full, plus its header and any XIB it loads.
3. **Check the change set as a unit** — not only the code. A change that alters behaviour,
   configuration, or architecture is incomplete without its changelog entry and its
   documentation update, and that omission is a finding in its own right.
4. **Map every finding to a rule.** Each finding must name the rule it breaks and link the
   guide page (or the repository file) that states it. A comment that cannot be traced to a
   rule is a suggestion, not a defect — label it as such.
5. **Report, do not rewrite.** Produce the review in the output format below. Only edit files
   when the request explicitly asks for fixes.

## What matters most in `hf-practices`

These are the checks that catch real defects in this repository. Work through
them before the generic ones.

- **Manual reference counting, everywhere.** Every `retain` is balanced by a `release` in `dealloc`, `[super dealloc]` comes last, and `@property (nonatomic, retain)` is used for objects while `(nonatomic, assign)` is used for primitives and delegates. An unbalanced retain is a leak and an over-release is a crash — both are **Critical** here because there is no ARC to catch them.
- **No ARC, no blocks, no modern literals.** The original code uses none of them (the Xcode 4.2 template's `@autoreleasepool` and `strong` compile under MRC and stay); keep changes consistent with the 2011-era style, and expect `-fno-objc-arc` when building with a modern Xcode.
- **Each sub-project is isolated.** A change must not introduce a dependency from one app to another or add a shared framework — the isolation is what makes them teachable.
- **Persistence differs per app and must stay idiomatic to what it teaches.** DrinkMixer loads its plist with `[[NSMutableArray alloc] initWithContentsOfFile:]` and saves with `[array writeToFile:atomically:YES]`; iBountyHunter obtains its `NSManagedObjectContext` from the `AppDelegate` and reads `Fugitive` objects through `NSFetchedResultsController`. Swapping one for the other defeats the lesson.
- **`IBOutlet` and `IBAction` are wired in Interface Builder.** A XIB rename or an outlet removed from the header without updating the XIB produces a runtime crash on load that compiles cleanly — check both sides.
- **Constants live in headers as `#define` macros** (for example `DrinkConstats.h` with `NAME_KEY`, `INGREDIENTS_KEY`, `DIRECTIONS_KEY`). A key changed in one place and not the other silently loses saved data.
- **Treat this as an archive** — no modernisation to ARC, Swift, Storyboards, or auto-layout, and no reformatting.

### Commands a reviewer should be able to quote

```bash
# open the individual <app>/<app>.xcodeproj in Xcode and run in a simulator
# add -fno-objc-arc under Build Settings → Other C Flags with a modern Xcode
```

## Tests

There are no XCTest targets and none are expected. Verification is building the affected sub-project and exercising it in a simulator, watching for leaks and over-releases with Instruments where the change touches memory management.

## Documentation and change control

See [Documentation & Change Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) and
[CHANGELOG Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting).

This repository uses **chlog fragments**. `CHANGELOG.md` is generated and is never edited by
hand.

- Every change ships a fragment created with `chlog new --kind <Kind> --body '…'`, staged in
  the **same commit** as the code. Kinds: `Added`, `Changed`, `Deprecated`, `Removed`,
  `Fixed`, `Security`.
- A backward-incompatible change to the public interface additionally carries `--breaking`.
  The kind alone never triggers a major bump.
- A hand-edited `CHANGELOG.md`, or a code change with no fragment under
  `.changes/unreleased/`, is a **Critical** finding — `chlog check` fails the build for it.
- Fragment bodies start with a lowercase verb in simple past tense, capitalise proper nouns
  (GitHub, Go, Docker), and wrap code identifiers and versions in backticks.
- `README.md` is updated whenever usage, setup, configuration, or architecture changes;
  `AGENTS.md` and `.github/copilot-instructions.md` whenever the workflow, commands, or
  structure changes. Documentation and code ship in one commit.

## Git Flow and pull-request hygiene

See [Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) and [Merge Guide](https://github.com/rios0rios0/guide/wiki/Merge-Guide).

- Branch names are `feat/`, `fix/`, `refactor/`, `chore/`, `test/`, or `docs/` followed by a
  ticket ID or a short slug — `feat/TICKET-000`, `fix/input-mask`.
- Commit subjects are `type(SCOPE): message`: simple past tense (`added`, `fixed`, `changed`,
  `removed`), lowercase first word, no trailing period, code identifiers in backticks.
- Branches are synchronised with `git rebase`, never `git merge`. A merge commit from the
  default branch inside a feature branch is a finding.
- Breaking changes are flagged in **three** places: the commit footer
  (`**BREAKING CHANGE:** …`), the changelog, and the pull-request description. One or two of
  the three is not enough.
- Versions follow [SemVer](https://semver.org/): MAJOR for incompatible changes, MINOR for
  features, PATCH for fixes.

## Security

See [Security](https://github.com/rios0rios0/guide/wiki/Security).

- **No hard-coded secrets.** API keys, tokens, passwords, and private keys belong in
  environment variables or a secret manager — never in source, tests, fixtures, or the
  changelog. A secret that reaches a commit must be rotated, not merely deleted.
- **Never write a PEM header sentinel or a realistic key shape into a fixture**
  (GitHub `ghp_` prefixes, OpenAI `sk-` prefixes, AWS `AKIA` prefixes, Slack `xoxb`
  prefixes, JWT-shaped strings, or the dashed `BEGIN …` banners). Gitleaks matches
  the shape, not the value, so a placeholder that merely *looks* like a credential
  fails the pipeline. Use inert placeholders such as `fixture-token-placeholder`.
- **Suppressions must be justified.** Entries in `.gitleaksignore`, `.trivyignore`,
  `.semgrepignore`, or `.codeql-false-positives` need a fingerprint, a dated comment, and a
  reason. A suppression added to silence a real finding is a Critical.
- Validate and sanitise every external input; use parameterised queries; apply least
  privilege; keep secrets out of logs.
- Dependency manifest changes are reviewed for new transitive vulnerabilities. When a fix
  exists, bump the version rather than suppressing the finding.

## What not to flag

A review that raises noise gets ignored. Do not report these:

- Anything that amounts to "this is old code". Modernising idiom, renaming identifiers, reformatting, or introducing a framework into a preserved archive is out of scope and destroys the historical record.
- Mixed Portuguese and English identifiers and UI strings — that is the original code.
- The absence of tests, linting, or a CI build (the workflows never build the code).
- Duplication between the five sub-projects — they are independent by design.
- Anything the guide does not require and this file does not list, unless it is a genuine correctness or security defect — say so plainly and label it a Suggestion.

## Review output format

```
## Code review: <branch or PR>

### Critical (must fix before merge)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule> (<guide page or repo file>)

### Warning (should fix)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule>

### Suggestion (optional)
- `path/to/file.ext:LINE` — <improvement>

### Change-control checklist
- [ ] Changelog fragment under `.changes/unreleased/` present for every change
- [ ] `README.md` updated if usage, setup, or architecture changed
- [ ] `AGENTS.md` and `.github/copilot-instructions.md` updated if the workflow, commands, or structure changed
- [ ] Commit messages follow `type(SCOPE): message` in simple past tense
- [ ] Breaking changes flagged in the commit footer, the changelog, and the PR description

### Verdict: APPROVE / REQUEST CHANGES
<one paragraph: the blocking findings, or why the change is ready>
```

## Severity

| Severity       | Use for                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Critical**   | An unbalanced retain/release, a broken XIB–outlet connection, a dependency between sub-projects, a leaked secret, an injection or authentication flaw, a missing changelog entry, a load-bearing invariant broken. |
| **Warning**    | Naming that departs from the guide, an unexplained magic value, a stale README or instructions file, a change that departs from the sub-project's original idiom. |
| **Suggestion** | Readability, consistency with neighbouring modules, and performance ideas that no rule mandates.                                     |

Rank findings most severe first, and state plainly when nothing blocks the merge — an empty
Critical section is a valid, useful review.
