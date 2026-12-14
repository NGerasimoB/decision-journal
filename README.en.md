# Decision Journal

**Record decisions, predictions and actual outcomes without rewriting the original rationale.**

Codex · 2026.12.14 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What it does

```text
$decision-journal Record a decision to use one advertising channel for a month and review cost per lead afterward.
```

A decision record with expected outcome and review criterion.

## Why use it

A month later you may remember the result better than the prediction. Separate records let you compare them without rewriting history.

## How it works

1. State the decision and reasons.
2. Record the expected result and review date.
3. Add the outcome and compare it with the original.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install the Codex skill from https://github.com/NGerasimoB/decision-journal, branch main.
Copy the root contents including resources, excluding .git, to $CODEX_HOME/skills/decision-journal/
(normally ~/.codex/skills/decision-journal/). Preserve local edits.
Check dependencies and skill discovery without running production tasks.
```

<details>
<summary><strong>Requirements</strong></summary>

Codex · Windows / macOS / Linux

Python 3.11+, standard library. Records live separately under ~/Documents/Codex/Дневник решений.

</details>

<details>
<summary><strong>Manual setup</strong></summary>

Download and extract the [ZIP](https://github.com/NGerasimoB/decision-journal/archive/refs/heads/main.zip) or run:

```sh
git clone --depth 1 https://github.com/NGerasimoB/decision-journal.git
```

Copy the extracted contents without `.git` to `$CODEX_HOME/skills/decision-journal/`. Defaults: `~/.codex` or `%USERPROFILE%\.codex` on Windows. Check this path: `skills/decision-journal/SKILL.md`.

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

In a new chat type `$decision-journal` and check the skill picker. Save local edits and replace only this skill folder to update. To uninstall, remove it and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Prompt | Result |
| :--- | :--- |
| `$decision-journal List earlier launch decisions` | Matching records |
| `$decision-journal Why did we choose this option?` | Original rationale |
| `$decision-journal Compare predictions with actual results` | Analysis of discrepancies |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Is every discussion saved?</strong></summary>

No. Recording needs an explicit request.

</details>

<details>
<summary><strong>Does the date schedule a reminder?</strong></summary>

No background notification is created.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.14 · First standalone publication of this package.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [SKILL.md](SKILL.md)
- [references/records.md](references/records.md)
- [scripts/journal.py](scripts/journal.py)

</details>

<details>
<summary><strong>License and sources</strong></summary>

No package-wide license is specified.

</details>

---

Packaged by [NGerasimoB](https://github.com/NGerasimoB) · [Skill catalog](https://github.com/NGerasimoB#readme)
