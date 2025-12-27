# Jpsonic Music Folder Path Prohibited Rules

## Overview
The primary rule for a Jpsonic music folder is that it must be a valid directory. Path validation checks the following:
- The path is not null or empty.
- The path does not contain parent directory traversal (`..`).
- The path is a valid filesystem path according to Java NIO (`Path.of()`).
- The path points to a directory (not a file).

## OS-Independent Prohibited Rules
| Short Name | Description | Example |
|------------|------------|---------|
| NullPath   | Path is null or empty | `null`, `""` |
| Traversal  | Path contains parent directory traversal | `/../foo`, `C:\foo\..\bar` |
| RootOnly   | Path refers to filesystem root | `/`, `\` |

## Windows-Specific Examples (Informative)
These are examples of how the OS interprets paths. The implementation does not explicitly prohibit them; they result from the OS's NIO behavior.

| Short Name | Description | Example |
|------------|------------|---------|
| BackslashRoot | Path starts with `\` (single backslash) | `\Users\Music` |
| UNCExample | UNC path pointing to a directory | `\\192.168.1.1\shared\testDirectory` |

> Note: Single backslash `\` paths or UNC paths pointing only to server/share (without a final folder) do not pass validation, as Java NIO treats the path as having no file name.

## Linux-Specific Examples (Informative)
| Short Name | Description | Example |
|------------|------------|---------|
| RootOnly   | Path is `/` | `/` |
| ValidDir   | Any regular directory path | `/home/user/Music` |
| Backslash  | Path containing `\` treated as literal | `/path\to\folder` |

## WSL-Specific Prohibited Rules (Supplementary)
At present, Jpsonic does not introduce additional path-level prohibited rules specific to WSL (Windows Subsystem for Linux). Path validation follows the same rules as Linux-Specific Prohibited Rules.  

Windows-specific path forms (e.g. UNC paths starting with `\\`) are already rejected by the existing validator.

## Notes on Performance and Practical Usage (Non-Prohibitive)
- Recommended folder locations for WSL or Linux users: `/mnt/c/Users/***/Music`, `/mnt/c/Users/***/Music2`, `/mnt/c/Users/***/Music3`.
- Avoid placing music folders in deeply nested or network-mounted paths that could degrade scanning performance.

## Why Prohibited Rules Table
- The prohibited rules are finite and well-defined.
- Typical users will rarely encounter them.
- Provides a clear communication bridge for reporting and documentation.

## In One Sentence
A Jpsonic music folder must be a valid directory; all OS-specific behaviors are handled naturally via the OS, with the rules table showing prohibited patterns for clarity and user guidance.