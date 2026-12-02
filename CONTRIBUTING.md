# Contributing

Thanks for taking the time to contribute! These guidelines apply to every repository under [@Mihir7027](https://github.com/Mihir7027) unless the repository has its own `CONTRIBUTING.md`.

## Ways to help

- **Report a bug** using the bug report form in the repository's Issues tab
- **Suggest a feature** using the feature request form
- **Improve the docs**: typo fixes and clearer examples are always welcome
- **Pick up an issue** labelled `good first issue` or `help wanted`

Please search existing issues before opening a new one. For security problems, don't open an issue; follow [SECURITY.md](SECURITY.md) instead.

## Before you start coding

For anything larger than a small fix, open an issue (or comment on an existing one) first so we can agree on the approach. This avoids wasted effort on changes that won't be merged.

## Workflow

1. Fork the repository and create a branch from `main`:
   - `feat/short-description` for new features
   - `fix/short-description` for bug fixes
   - `docs/short-description` for documentation
2. Make your change in small, focused commits.
3. Add or update tests where it makes sense.
4. Make sure the project builds and all checks pass locally.
5. Open a pull request against `main` and fill in the template.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add BLE reconnect with exponential backoff
fix(onboarding): handle missing location permission on Android 14
docs: explain how to run the sample app
```

## Code style

**Kotlin / Android**

- Follow the official [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- Run `./gradlew ktlintCheck` or `./gradlew detekt` if the project has them configured
- Prefer Jetpack Compose for new UI and keep business logic out of composables
- Run `./gradlew test` before pushing

**Dart / Flutter**

- Run `dart format .` and `flutter analyze` with no warnings
- Run `flutter test` before pushing
- Keep widgets small and move logic into providers, notifiers or use cases

**General**

- No secrets, API keys, keystores or `google-services.json` files in commits
- Keep public APIs documented with KDoc or Dart doc comments
- Don't mix unrelated refactors into a feature or fix PR

## Pull request review

- I aim to give a first response within a week; ping the PR if it has been quiet longer than that
- Reviews may ask for changes. That's a normal part of the process, not a rejection
- PRs are usually squash-merged, so the PR title should read as a good commit message

## Licensing

By contributing, you agree that your contributions are licensed under the same license as the repository you're contributing to.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
