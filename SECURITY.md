# Security

Helm has no release yet, so only `main` is supported.

## Reporting a problem

Report a vulnerability privately through GitHub: on the repo's Security tab, choose "Report a vulnerability". Don't open a public issue for it.

Say which commit you tested, how to reproduce the problem, and what an attacker gains. You'll get a reply within seven days.

## What counts

Helm will open untrusted files, run language servers and terminals, and host coding agents that edit files. These reports are in scope:

- A crafted file that crashes Helm, hangs it, or makes it read or write outside what you opened.
- A language server, terminal or agent getting access that Helm didn't grant it.
- A dependency with a known advisory that `cargo deny` missed.

Bugs in a language server or agent itself go to that project.
