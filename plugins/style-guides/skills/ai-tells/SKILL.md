---
name: "ai-tells"
description: "AI writing tells in docs: em dash overuse, adjective stacks, soft closes, triple-bullet cataloging, and generic prose, each with a detection hint and a before and after example. Use when reviewing a doc for prose that reads as machine-written. For writing the rules of a style guide, use style-guide-patterns."
---

# AI Tells

A tell is a habit of wording that makes a reader suspect nobody checked the text. Each tell below is harmless once. It becomes a tell when it repeats, or when it stands where a fact should be.

This skill reviews a doc and reports. It does not rewrite the doc unless the user asks.

## Procedure

1. Read the whole doc before judging any line. Several tells are about repetition, and one instance tells you little.
2. Skip code blocks, command output, and quoted text. A tell inside a quotation belongs to the person quoted.
3. Report each tell with the file, the line number, the name of the tell, and a suggested rewrite.
4. Flag em dash overuse. Never delete or replace every em dash: a correct em dash is not a tell (see the first section).
5. When a rewrite needs a fact you do not have (a number, a name, a version), say which fact is missing. Do not invent one.
6. Change the file only when the user asks, and then only the lines you reported.

Report format, one line per finding:

```text
docs/setup.md:14  adjective stack  "powerful, flexible, and intuitive CLI"
  Suggest: "The CLI has three commands: init, sync, and status."
```

## Em dash overuse

**What it is.** The em dash used as the default joint between clauses, several times on one page.

**How to detect it.** Count the em dashes on the page, then test each one: would a comma, parentheses, a colon, or a new sentence do the same job? If yes, flag that dash. Flag the page when it has several. An em dash that marks a sharp break in thought, used once where no other mark fits, is correct. Leave it alone and do not report it.

To list the candidates in a file:

```bash
grep -n $'\u2014' docs/setup.md
```

**Before**

```markdown
The cache — which lives in Redis — expires after an hour. Restart the worker — it reads the config only at startup — and the new limit applies.
```

**After**

```markdown
The cache (which lives in Redis) expires after an hour. Restart the worker, because it reads the config only at startup. The new limit then applies.
```

## Adjective stack

**What it is.** Two or more adjectives of praise in a row, with no fact behind any of them. The README of this repo names the usual one: "powerful, comprehensive, world-class".

**How to detect it.** Look for a list of adjectives before a noun, or after "is" and "are". For each adjective ask: "measured how?" If the doc gives no answer, flag the stack. The rewrite states what the thing does, or one fact the reader can check.

**Before**

```markdown
Acme Sync is a powerful, comprehensive, world-class tool for moving data.
```

**After**

```markdown
Acme Sync copies tables between two Postgres databases and resumes where it stopped after a failure.
```

## Soft close

**What it is.** A last sentence or paragraph that adds no information: a wish, a summary of what the reader has just read, or an offer of more help.

**How to detect it.** Read the last sentence of each section and of the doc. Delete it in your head. If the reader loses nothing, flag it. The rewrite ends on the last fact, or on the next action the reader takes.

**Before**

```markdown
Run `acme sync` to start the first copy.

With these steps in place, you are well on your way to a smooth and reliable sync. Happy syncing!
```

**After**

```markdown
Run `acme sync` to start the first copy. It prints one line per table and exits 0 when every table matches.
```

## Triple-bullet cataloging

**What it is.** A list of exactly three bullets, each a bold label and a short phrase, where the three items overlap or were chosen to fill the shape. It often shows up section after section.

**How to detect it.** Flag a three-item list when the items are not parallel facts, when two of them say the same thing, or when most sections of the doc have such a list. A list of three is fine when the thing has three parts. The rewrite keeps the items that carry a fact, in a sentence or in a list of the true length.

**Before**

```markdown
- **Fast**: Built for speed.
- **Reliable**: Works when you need it.
- **Scalable**: Grows with your needs.
```

**After**

```markdown
A sync holds one connection per table, so the number of tables it copies at once is limited by the connection limit of the target database.
```

## Generic prose

**What it is.** Sentences that would be equally true in the docs of any other product, because they name no thing, number, command, or condition.

**How to detect it.** Take the sentence out of the doc and ask whether it could be pasted into another project's README unchanged. If yes, flag it. Openers such as "In today's fast-paced world" and "It is important to note that" are common carriers. The rewrite names the specific thing, or the sentence goes.

**Before**

```markdown
In today's fast-paced world, keeping data in sync is more important than ever. Configuration is a key part of any successful setup.
```

**After**

```markdown
Set `ACME_TARGET_URL` before the first run. Without it, `acme sync` exits with code 2.
```

## What is not a tell

- One em dash that marks a sharp break in thought.
- One adjective that carries a checkable claim, such as "idempotent" or "read-only".
- A closing line that gives the next step or a link to the reference.
- A list of three when there are three things.
- A general sentence that introduces a section and is followed at once by the specifics.

Report what repeats or what stands in for a fact. Leave the rest.
