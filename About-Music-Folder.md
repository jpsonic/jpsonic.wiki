# Jpsonic Music Folder Path Prohibited Rules

## Overview

Jpsonic defines a strict but *practical* set of prohibited rules for music folder paths.
These rules are derived directly from Jpsonic’s **actual implementation and test cases**,
not from general filesystem theory.

The purpose is to prevent **accidental duplicate registration, unintended overlap,
and unsafe path usage** that commonly occur in everyday user operations.

This is intentionally a **finite prohibition list**.
If real-world issues arise, new rules can be added explicitly.

---

## OS-Common Prohibited Rules

| Category | Short Name | Description | Simple Example |
|--------|------------|-------------|----------------|
| Common | EMPTY | Null, empty, or whitespace-only paths are rejected | `""` ❌ |
| Common | TRAVERSAL | Path traversal using `..` is not allowed | `/music/../other` ❌ |
| Common | NO_FILENAME | Paths whose `Path.getFileName()` is `null` are rejected (no terminal directory) | `/` ❌ |
| Common | INVALID_PATH | Paths rejected by `Path.of()` are invalid | `*invalid*` ❌ |
| Common | OVERLAP | Nested or overlapping music folders are prohibited | `/music` + `/music/rock` ❌ |

---

## Windows-Specific Prohibited Rules

| Category | Short Name | Description | Simple Example |
|--------|------------|-------------|----------------|
| Windows | LEADING_BACKSLASH | Single leading backslash paths are rejected (unless UNC conditions are met) | `\music` ❌ |
| Windows | UNC_PARTIAL | Incomplete UNC paths are rejected | `\\server` ❌ |
| Windows | UNC_SHARE_ROOT | UNC share roots without a subdirectory are rejected | `\\server\share` ❌ |

> Notes:
> - UNC paths are conditionally accepted **only when they resolve to an actual directory**.
> - Mapped drives (e.g. `Z:\music`) are valid because they are normal filesystem paths.

---

## Linux-Specific Prohibited Rules

| Category | Short Name | Description | Simple Example |
|--------|------------|-------------|----------------|
| Linux | WINDOWS_UNC | Windows UNC-style paths are rejected | `\\server\share` ❌ |
| Linux | BACKSLASH_ROOT | Backslash-prefixed pseudo-roots are rejected | `\:` ❌ |

---

## WSL-Specific Prohibited Rules (Supplementary)

At present, Jpsonic does not introduce additional path-level prohibited rules that are specific to WSL (Windows Subsystem for Linux).  
Path validation follows the same rules as **Linux-Specific Prohibited Rules**.

Windows-specific path forms (for example, UNC paths starting with `\\`) are already rejected by the existing validator.

**Note:**

When using Jpsonic on WSL, music folders are recommended to be placed under the Windows-mounted paths such as:

- `/mnt/c/Users/<username>/Music`
- `/mnt/c/Users/<username>/Music2`
- `/mnt/c/Users/<username>/Music3`

These locations provide better I/O performance and more predictable filesystem behavior compared to paths inside the WSL virtual filesystem (e.g. `/home`, `/var`).

This is **not a prohibited rule**. Paths outside `/mnt` are technically valid, but users may experience slower scans or higher overhead depending on their environment.

---

## Supplementary Rules (Design Intent)

- Validation is performed **at registration time in the Controller**, not in the Service.
- The goal is **accidental duplication prevention**, not perfect filesystem modeling.
- Symbolic links and OS-level tricks can bypass these rules by design.
- The validator intentionally avoids deep OS namespace semantics.

---

## Why a “Prohibited Rules” List?

- A universal whitelist is unrealistic across OS boundaries.
- A prohibited list is:
  - Explicit
  - Finite
  - Easy to reason about
  - Easy to extend
- Under normal usage, users almost never hit these rules.
- When triggered, they indicate a *meaningful configuration mistake*.

---

## In One Sentence

> **Jpsonic prevents everyday, unintentional music folder duplication by rejecting only paths that are proven—by code and tests—to cause real operational problems.**
