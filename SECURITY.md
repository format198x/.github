# Security

Format198x crates parse untrusted input: disk images, tape dumps and media files
of unknown provenance. A malformed file must not panic, over-read, or exhaust
memory in a caller that is merely trying to open it.

Report a vulnerability privately through GitHub's
[security advisory](https://github.com/format198x/format198x/security/advisories/new)
form rather than a public issue.

Include the input that triggers it where you can. A failing test case is the
fastest possible report.
