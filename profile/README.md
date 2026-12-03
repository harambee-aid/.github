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
| [connectors](https://github.com/harambee-aid/connectors) | KoboToolbox and CSV sources, the SDP client |
| [cli](https://github.com/harambee-aid/cli) | The `harambee` command |
| [mock-sdp](https://github.com/harambee-aid/mock-sdp) | A mock SDP for offline development and tests |

## Principles

- **Stage, never pay.** Harambee never starts a disbursement and never holds funds.
- **Your data stays yours.** Beneficiary data goes from your source to your SDP and
  nowhere else.
- **Open.** Apache-2.0, built in public.

## Try it

```sh
npm install -g @harambee-aid/cli
```

The [CLI readme](https://github.com/harambee-aid/cli#try-it-without-an-sdp) walks through
a full round against the mock SDP, with sample registrations, in a few minutes.

## Status

Version 0.1.1 of the three packages is on npm. The whole flow has run end to end against
a real SDP 7.1.0 on testnet, staging disbursements up to `READY`, and against a mock SDP.
It has not run in a live program yet, and a real KoboToolbox form is still to be tried, so
treat it as a pre-release.

Contributions are welcome. Start with issues labeled
[good first issue](https://github.com/search?q=org%3Aharambee-aid+label%3A%22good+first+issue%22+is%3Aopen&type=issues)
and read the [contributing guide](https://github.com/harambee-aid/.github/blob/main/CONTRIBUTING.md).
