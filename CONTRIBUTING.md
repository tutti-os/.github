# Contributing to Tutti OS

Thanks for contributing to Tutti OS.

This guide applies to public repositories in the `tutti-os` GitHub organization
unless a repository provides more specific local instructions.

## Start With an Issue or a Pull Request

You do not need to open an issue before every pull request.

Open an issue first when:

- the change is large or changes product behavior;
- the design is unclear;
- the work may affect compatibility, security, or public APIs.

Direct pull requests are welcome when the change is focused and includes enough
context for maintainers to review it.

## Pull Request Expectations

Please make pull requests easy to review:

- Keep the change focused.
- Explain what changed and why.
- Include test evidence or explain why tests were not run.
- Mention compatibility, migration, security, performance, or UX risks.
- Update docs when behavior changes.

## Pull Request Titles

Use a conventional commit style title when possible:

```text
feat: add external contribution notifications
fix(cli): handle missing config file
docs: clarify contribution workflow
test: cover webhook filtering
chore: update project metadata
```

Recommended types:

```text
feat
fix
docs
test
refactor
perf
build
ci
chore
revert
```

Some repositories may enforce this title format with GitHub checks.

## AI/LLM-Assisted Contributions

AI-assisted contributions are allowed, but the contributor remains responsible
for the result.

If you used AI/LLM tools, disclose:

- the tool or model used;
- which parts were AI-assisted;
- how you reviewed and verified the output.

Do not submit unreviewed AI-generated code, prose, tests, or configuration.
You must be able to respond to review comments yourself.

## Review Process

Maintainers may ask for smaller scope, tests, documentation, or design changes.
This is normal review work and helps keep the project maintainable.

Large or unclear pull requests may be redirected to an issue or discussion
before code review continues.

## Security

Please do not report security vulnerabilities in public issues.
Use the repository security policy when available, or contact the maintainers
privately.
