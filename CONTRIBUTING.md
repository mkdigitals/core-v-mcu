# Contributing to CORE-V MCU

Thank you for your interest in contributing to the CORE-V MCU project! We welcome contributions from the community.

## Getting Started

Please read our [GitHub Workflow Documentation](docs/github.md) for detailed information about:
- Setting up your development environment
- Creating branches and commits
- Opening pull requests
- **Assigning reviewers to your pull requests**
- Signing commits

## How to Assign Reviewers

After opening a pull request, you should request reviews from appropriate team members:

### Using GitHub Web Interface

1. Go to your pull request page
2. Find the "Reviewers" section in the right sidebar
3. Click the gear icon or "Reviewers" text
4. Select the reviewers you want to assign
5. Click outside to confirm

### Using GitHub CLI

```bash
gh pr edit <PR-number> --add-reviewer <username>
```

### For Contributors from Forks

If you don't have write access to assign reviewers directly:
- Mention reviewers in your PR description: `@username please review`
- Add a comment requesting a review
- Contact the project maintainers

## Code Review Process

1. **Submit your PR**: Create a pull request with a clear title and description
2. **Request reviewers**: Assign appropriate reviewers based on the changes
3. **Address feedback**: Respond to review comments and make necessary changes
4. **Re-request review**: After making changes, use the "Re-request review" button
5. **Approval**: Once approved, a maintainer will merge your changes

## Pre-commit Checks

All pull requests must pass the following checks:

### Verilator Lint Check

```bash
fusesoc --cores-root . run --target=lint --setup --build openhwgroup.org:systems:core-v-mcu
```

If you introduce lint warnings, either fix them or add waivers to `rtl/core-v-mcu/verilator.waiver`.

### Verible Format Check

```bash
util/format-verible
```

This enforces standard formatting. You must install [Verible v0.0-1051-gd4cd328](https://github.com/google/verible/releases/tag/v0.0-1051-gd4cd328).

## Commit Guidelines

- Write clear, descriptive commit messages
- Sign all commits with `git commit -s` (see [ECA documentation](docs/github.md#eca-and-signing-commits))
- Keep commits focused and atomic
- Reference issues in commit messages when applicable

## Questions?

- Open an issue for feature requests or bug reports
- Join the discussion on existing issues
- Check the [documentation](docs/) for more information

## Code of Conduct

Be respectful and constructive in all interactions. We're all here to build great things together!
