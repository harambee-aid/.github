# Harambee

Open-source tools that carry beneficiary data from the field to a draft cash
disbursement on the [Stellar Disbursement Platform](https://stellar.org/sdp) (SDP).

*Harambee* is Swahili for "all pull together".

Aid teams collect registrations in KoboToolbox or ODK, then spend days cleaning
spreadsheets before anything can be paid, and again afterwards to reconcile for
donors. Harambee automates the cleaning and the reconciling, and leaves the one
decision that matters, releasing the money, with your own approver.

## How it works

1. Read submissions from KoboToolbox or a CSV export.
2. Map form fields, normalize phone numbers, drop duplicates, work out amounts.
3. Stage the disbursement in SDP, where it waits as `READY`. Nothing is paid until your
   SDP approver starts it.
4. Sync payment status back, sample paid beneficiaries for monitoring, and build
   the donor report.

## Repositories

| Repo | What it does |
|---|---|
| [core](https://github.com/harambee-aid/core) | Pure logic: mapping, validation, dedupe, amount rules |
| [connectors](https://github.com/harambee-aid/connectors) | KoboToolbox, CSV, ODK Central and CommCare sources, and the SDP client |
| [cli](https://github.com/harambee-aid/cli) | The `harambee` command |
| [mock-sdp](https://github.com/harambee-aid/mock-sdp) | A mock SDP for offline development and tests |

## Principles

- **Stage, never pay.** Harambee never starts a disbursement and never holds funds.
- **Your data stays yours.** Beneficiary data goes from your source to your SDP. The CLI
  also writes local files that need appropriate access controls.
- **Open.** Apache-2.0, built in public.

## Try it

```sh
npm install -g @harambee-aid/cli
```

The [CLI readme](https://github.com/harambee-aid/cli#try-it-without-an-sdp) walks through
a full round against the mock SDP, with sample registrations, in a few minutes.

## Status

The published [core](https://www.npmjs.com/package/@harambee-aid/core),
[connectors](https://www.npmjs.com/package/@harambee-aid/connectors) and
[CLI](https://www.npmjs.com/package/@harambee-aid/cli) packages are on npm. The CLI flow
has run end to end against a real SDP 7.1.0 on testnet, staging a disbursement up to
`READY`, and against a mock SDP. It has not run in a live program, and a real KoboToolbox form
is still to be tried. On main, the ODK Central and CommCare connectors have unit tests
but have not been tested against live servers. They are not yet released or wired into
the CLI. Treat the packages as pre-release.

Contributions are welcome. Start with issues labeled
[good first issue](https://github.com/search?q=org%3Aharambee-aid+label%3A%22good+first+issue%22+is%3Aopen&type=issues)
and read the [contributing guide](https://github.com/harambee-aid/.github/blob/main/CONTRIBUTING.md).
