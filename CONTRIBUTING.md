# Contributing

Bug reports, questions and small pull requests are welcome.

## Reporting a bug

Open an issue with the input, what you expected and what happened. A failing test is the best report. For a
vulnerability, follow the [security policy](SECURITY.md) instead.

## Pull requests

- Keep one change per pull request. For anything larger than a fix, open an issue first.
- Add a test that fails without your change.
- Run the tests as the README of the repository describes. GitHub Actions runs the same commands.
- Money is never a float: use integer minor units or `Decimal`, as the surrounding code does.
- Avoid new dependencies. Most of these projects have none on purpose.
- If the behaviour changes, change the README in the same pull request, including what the project does not cover.

Contributions are accepted under the MIT licence of the repository.
