# readme.md — A Technical Puzzle-Driven README

This README doesn't just describe the repository — it makes you earn the map.
Each section below poses a small technical puzzle. Solve it (or peek at the
hint) to unlock the context you need to understand what lives in this repo
and how the pieces connect.

## How to use this file

1. Read the puzzle.
2. Try to solve it yourself first.
3. Expand the `<details>` block for the hint and the answer.
4. Follow the linked file to see the real thing in action.

---

### Puzzle 1 — The Vanishing Words

> A sentence goes into a model. The model never sees "words" — only numbers.
> What is the name of the process that turns `"Hello, world!"` into a
> sequence of integers, and what are the discrete units called along the way?

<details>
<summary>Hint</summary>

Think about how text gets normalized, split, and mapped to IDs before it
ever reaches a neural network.
</details>

<details>
<summary>Answer</summary>

**Tokenization.** The discrete units are **tokens** — words, subwords, or
byte-level pieces, each mapped to an integer ID in a vocabulary.

Full write-up: [`tokenization_description.md`](tokenization_description.md)
</details>

---

### Puzzle 2 — Eight Doors, One Wiki

> There is a small reference wiki hidden in this repo. It has exactly eight
> topic pages plus one entry point. If you wanted to learn about the treaty
> governing lunar resource use, which single file would you open first, and
> what file links you there?

<details>
<summary>Hint</summary>

Start at the front door, not a side door.
</details>

<details>
<summary>Answer</summary>

Start at [`wiki/README.md`](wiki/README.md), which indexes every page,
including [`wiki/Artemis-Accords.md`](wiki/Artemis-Accords.md) — the page
covering that treaty.
</details>

---

### Puzzle 3 — The Workspace That Points at Itself

> Two nearly identical files in this repo (`kernals.code-workspace` and
> `kernalsv2.jsonc`) both declare a single folder. What path do they point
> to, and why might a project keep two versions of the same trivial config?

<details>
<summary>Hint</summary>

Open both files and compare the `"folders"` array.
</details>

<details>
<summary>Answer</summary>

Both point to `"."` — the repository root itself. Keeping a `v2` alongside
the original is a common (if messy) pattern when experimenting with editor
settings without breaking an existing workspace file.

See: [`kernals.code-workspace`](kernals.code-workspace),
[`kernalsv2.jsonc`](kernalsv2.jsonc)
</details>

---

## Map of the repository

| Path | What it is |
|---|---|
| [`tokenization_description.md`](tokenization_description.md) | Explains how text becomes tokens for LLM processing |
| [`wiki/`](wiki/README.md) | A small standalone wiki on space exploration |
| [`kernals.code-workspace`](kernals.code-workspace) / [`kernalsv2.jsonc`](kernalsv2.jsonc) | Editor workspace configs |

## Contributing a puzzle

Adding new content to this repo? Add a matching puzzle here that points to
it, so future readers can discover it the same way — by solving something
first.
