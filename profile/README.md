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
3. Stage a **draft** disbursement in SDP. Nothing is paid until your SDP approver
   releases it.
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

- **Drafts only.** Harambee never starts a disbursement and never holds funds.
- **Your data stays yours.** Beneficiary data goes from your source to your SDP and
  nowhere else.
- **Open.** Apache-2.0, built in public.

## Status

Early development. The packages are not ready for production use yet.
