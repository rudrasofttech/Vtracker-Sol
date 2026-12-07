# Contributing to WebStats

Thanks for helping improve WebStats. Bug reports, fixes, new report features, documentation and translations are all welcome.

## Ways to help

- **Report a bug.** Open an issue using the bug report form. Include steps to reproduce it, what you expected and what happened.
- **Suggest a feature.** Open an issue using the feature request form, and describe the problem it solves before the solution.
- **Pick up an issue.** Issues labelled `good first issue` are small and well described. Comment on the issue before you start, so two people don't work on the same thing.
- **Improve the docs.** Fixes to the README, setup steps and code comments are always useful.

For anything bigger than a small fix, open an issue first so we can agree on the approach before you write the code.

## Setting up

Follow [Getting started](README.md#getting-started) in the README to run WebStats locally with your own database and secrets.

Never commit real connection strings, API keys or signing keys. Use `dotnet user-secrets` for local values. `appsettings.Development.json` is ignored by git for this reason; don't force-add it.

## Making a change

1. Fork the repository and create a branch from `master` with a short descriptive name, such as `fix-bounce-rate` or `feature-csv-export`.
2. Make your change. Keep each pull request to one topic.
3. Build and test it:
   ```bash
   dotnet build VisitTracker.Web
   ```
   Then run the app and check the pages your change affects, ideally with test visits from `tracker-test.html`.
4. Open a pull request against `master` and fill in the template.

### Code guidelines

- Follow the style of the surrounding code: four-space indentation and the existing naming conventions.
- Keep database access in `VisitTracker.DataContext` and shared report logic in `VisitTracker.Web/Helpers`, so pages classify visits the same way.
- Leave bots out of report numbers by default.
- Show visitor data in aggregate. Don't add features that display IP addresses, visitor IDs or precise coordinates on report pages.
- **Database changes:** add a new numbered script to `db` (for example `005_add_goal_table.sql`) and update the entity classes in `VisitTracker.Models` to match. Make scripts safe to run twice where you can, using `IF NOT EXISTS` checks.
- **Tracker changes:** edit `wwwroot/vt.ts` and commit the compiled `vt.js` with it (`tsc` from the `VisitTracker.Web/wwwroot` folder). The tracker runs on other people's websites, so keep it small, dependency-free and careful with errors.

### Commit messages

Write a short summary line in the imperative, such as "Fix scroll depth on short pages", followed by more detail if needed. Reference the issue it addresses, for example `Fixes #12`.

## Reviews

A maintainer will review your pull request, may ask for changes, and merges it once it's ready. Automated checks must pass first.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE), the same license as the project.

## Code of conduct

Everyone taking part in this project is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
