<!--
SPDX-FileType: DOCUMENTATION
SPDX-FileCopyrightText: 2026 H2Lab Development Team
SPDX-License-Identifier: Apache-2.0
-->
# Contributing to silicore-knowledge

Thank you for considering a contribution! Contributions are accepted through
GitHub [issues](https://github.com/h2lab/silicore-knowledge/issues) and
[pull requests](https://github.com/h2lab/silicore-knowledge/pulls). By
participating you agree to follow the [code of conduct](CODE_OF_CONDUCT.md),
and your contributions are licensed under [Apache-2.0](LICENSE).

## Reporting issues

Before opening an issue, search the existing ones to avoid duplicates. A clear
issue states one problem or request, with a descriptive title.

For bug reports, include:

- the silicore-knowledge version (`pip show silicore-knowledge`) or git commit;
- the Python version, host OS, and deployment method;
- the relevant configuration, with secrets and sensitive details removed;
- the commands or API calls needed to reproduce the problem;
- the expected and observed behavior, and relevant redacted error output.

Do not publish credentials, sensitive documents, or unredacted logs. For
feature requests, describe the use case and expected behavior. For suspected
security vulnerabilities, follow the [security policy](SECURITY.md) instead of
opening a public issue.

## Submitting pull requests

1. Fork the repository and create a topic branch from `main`.
2. Keep each pull request focused on a single change.
3. Follow the project conventions:
   - Write code and documentation in English.
   - Support Python 3.12+, format with Black (100 columns), and keep Flake8
     clean; when they disagree, Black wins.
   - Use precise type annotations and keep `src/` clean under strict Mypy.
   - Use NumPy-style docstrings for documented APIs.
   - Add [REUSE](https://reuse.software/)-compliant SPDX headers to new files.
4. Add or update tests for behavior changes, including failure and boundary
   cases. Keep tests independent of external services and the network where
   practical, using fixtures or in-memory fakes.
5. Update the documentation in `doc/` and the README when behavior, commands,
   or configuration change.
6. Write clear commit messages explaining the *why* of the change.

The service provides documentary results only: it must not access GDB, OpenOCD,
target hardware, or approval decisions. Treat ingested content as untrusted and
preserve the quarantine, authorization, provenance, and workspace boundaries
described in the [architecture](doc/architecture.md).

### Required checks

Run the relevant Tox environments locally before submitting Python changes:

```console
tox -e py312     # tests
tox -e lint      # Black and Flake8
tox -e typecheck # strict Mypy on src/
```

CI runs these checks and a REUSE compliance check. The default Tox suite also
includes `py313` when that interpreter is available.

## Review process

Maintainers review pull requests as time permits. Be responsive to review
comments and push follow-up commits to the same branch. Small, well-tested, and
well-described pull requests are easier to review.
