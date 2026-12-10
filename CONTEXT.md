# l.py

Cross-platform directory lister, ls/dir-like with fd-style usability.

## Language

**Target**:
A command-line argument naming what to list. It is a directory only if it ends in a slash, or is `.`, `..` or a drive root; its entries are then listed. If it is an existing file, that file is listed. Anything else is a wildcard pattern matched against entry names; text with no wildcard characters matches as a substring (fd-style). A bare name that is also a directory is still a pattern: the directory shows as one Entry and its contents are not listed. No Target means the current directory. Never subject to the Skip list or Exclude list.
_Avoid_: path, pattern (each covers only part of the meaning)

**Entry**:
One file, directory, or link shown as one line in a listing.

**Printed name**:
An Entry's name as output: relative to the current directory, so a directory Target is included (`sub/deep.py` for Target `sub/`). The current directory adds nothing (`deep.py`).
_Avoid_: path (a printed name may be relative or use a different separator style)

**Link**:
An Entry that points at another name. Shown as `name -> target`, never followed.

**Flat listing**:
Recursive output as one list of Entries with relative paths, sorted across the whole tree.
_Avoid_: tree

**Directory-grouped order**:
A flat listing where the Entries of one directory stay adjacent, sorted within each directory. Same lines as a flat listing, no headers.
_Avoid_: grouped listing, tree (headers per directory are not wanted)

**Palette**:
The colors applied to Entry names, taken from `LS_COLORS` over built-in defaults.

**Skip list**:
Directory names (wildcards allowed) that a recursive listing shows as Entries but does not descend into. Never applies to a Target.

**Exclude list**:
Name patterns for files and directories that a listing hides entirely; an excluded directory is not entered. A pattern follows the Target matching rule: no wildcard means substring, a wildcard means the whole name must match. Unlike the Skip list, it applies to files and its matches are not shown.
_Avoid_: ignore list, filter

**Summary**:
The footer with file count, directory count, total size, and free space.

**Lossy name**:
An Entry name that had to be altered to be printed, so it cannot be reliably copied and pasted.
