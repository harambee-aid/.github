# Contributing to Harambee

Thanks for helping. Harambee moves beneficiary data from the field to the Stellar
Disbursement Platform, so small mistakes can affect real people. The rules below keep
that safe and keep reviews quick.

## Never post real beneficiary data

Issues, pull requests, tests, fixtures and logs must use invented data only. Do not
paste real names, phone numbers, IDs or exports, even partly redacted. If you hit a bug
with real data, describe the shape of the data instead.

## Finding work

- Look for issues labeled `good first issue`, or `Stellar Wave` during a Wave.
- Comment on the issue before you start so two people do not do the same work.
- If an issue is unclear, ask. A short question saves a long review.

## Setting up

Every repo uses Node 22 or newer and pnpm.

```sh
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

All four checks must pass before you open a pull request. CI runs the same ones.

The repos depend on each other through npm:
[`core`](https://github.com/harambee-aid/core) is used by
[`connectors`](https://github.com/harambee-aid/connectors), and both are used by
[`cli`](https://github.com/harambee-aid/cli). To test a change across repos, link the
local copy with `pnpm link` and say so in your pull request.

## Pull requests

- One change per pull request, linked to its issue with `Closes #123`.
- Add or update tests. A bug fix needs a test that fails without the fix.
- Keep the diff small. Do not reformat files you did not need to touch.
- Explain what you ran and what you saw in the pull request description.

## Commit messages

One short line in conventional style, for example `fix: reject empty phone numbers`.
Use `feat`, `fix`, `docs`, `test`, `refactor` or `chore`.

## Code style

- TypeScript in strict mode, no `any` without a comment saying why.
- Amounts are decimal strings, never floats.
- Comments explain why, not what. Most code needs none.
- No secrets in code, tests or logs. API keys come from environment variables.

## Using AI tools

You may use them, but you own the result. Submit only code you understand and have run.
Untested or unexplained generated code will be closed.

## Code of conduct

Everyone who takes part follows the
[Code of Conduct](https://github.com/harambee-aid/.github/blob/main/CODE_OF_CONDUCT.md).
Be kind, assume good intent, and remember that the people behind the data are real.

## Contributing and safety

Pull requests touching `.github/`, `.vscode/`, lockfiles, package scripts, or binaries need a maintainer's review. The safety check blocks risky changes for review; passing it does not replace reading the changes.

## Reporting security problems

Do not open a public issue. Use the repository's private vulnerability reporting
(Security tab, then Report a vulnerability).

## License

By contributing you agree that your work is released under the Apache-2.0 license.
