# Jpsonic Music Folder Path Prohibited Rules

## Overview

The primary rule for a Jpsonic music folder is that it must be a valid directory. Path validation checks the following:
- The path is not null or empty.
- The path does not contain parent directory traversal (`..`).
- The path is a valid filesystem path according to Java NIO (`Path.of()`).
- The path points to a directory (not a file).

## OS-Independent Prohibited Rules

| Path Example                  | Result       |
| ----------------------------- | ----------- |
| null / empty string           | ❌ Rejected |
| `/../foo` (path traversal)    | ❌ Rejected |
| `/` or `\` (root only)       | ❌ Rejected |

## OS-Dependent Prohibited Rules

| OS      | Path Example         | Result                                      |
| ------- | ------------------ | ------------------------------------------- |
| Linux   | `\foo`              | ❌ Rejected                                 |
| Linux   | `\\server\share`    | ❌ Rejected                                 |
| Windows | `\foo`              | ❌ Rejected                                 |
| Windows | `\\server\share`    | ⭕ Pass (limited acceptance, directory required) |


## WSL-Specific Prohibited Rules (Supplementary)

At present, Jpsonic does not introduce additional path-level prohibited rules that are specific to WSL (Windows Subsystem for Linux). Path validation follows the same rules as Linux-Specific Prohibited Rules.

Note: There are no additional prohibitions beyond the Linux-specific rules. Performance considerations may make certain mount points more suitable (see Notes on Performance and Practical Usage).

## Notes on Performance and Practical Usage (Non-Prohibitive)

- For best performance under WSL (Windows Subsystem for Linux), it is recommended to place your music folders under `/mnt/c/Users/***/Music`, or additional directories like `Music2`, `Music3`, etc.  
- This recommendation is due to the way WSL handles mounted Windows drives; Jpsonic itself imposes no restriction on other paths, but using these locations can reduce potential overhead during library scans.

