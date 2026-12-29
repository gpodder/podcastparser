# Contributing to this repository

We are strongly against any form of automated code generation,
and will reject contributions obviously created with such tooling.

How you arrive at your solution and what tools you use
is up to you, however contributions must:

 - be easy to review for humans
 - not make the codebase harder to maintain
 - be created, discussed and owned by humans
 - not be contaminated by tooling

To clarify what we mean with "contaminated by tooling":

 - LLM `Co-authored-by` tags
 - Vim modelines, Emacs file-variables (`-*-`), `.vscode`, etc
 - Editor misconfigurations (whitespace at end of line, "no newline at end of file", etc..)
 - Unnecessarily verbose comments likely inserted by automated tooling
 - Anything else that a reasonable human being wouldn't do when writing code by hand

