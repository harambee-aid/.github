# Security policy

Harambee handles registrations of vulnerable people and prepares payments, so we take
reports seriously.

## How to report a problem

Please do not open a public issue. Report it privately through GitHub:

1. Open the repository the problem is in (`core`, `connectors`, `cli` or `mock-sdp`).
2. Go to the **Security** tab and choose **Report a vulnerability**.

Include what you found, the steps to reproduce it with invented data, and the version.
Never include real beneficiary data or a real API key in a report.

## What we care most about

- Personal data leaving the machine, ending up in a log or an error message, or being
  written to a file anyone can read.
- A secret, such as an SDP API key or a Kobo token, appearing in output or being sent to
  a host other than the one configured.
- Anything that lets Harambee start a disbursement. It must only stage one.
- A way for the same person to be paid twice that the ledger should have stopped.
- A way to make `push` upload a file other than the one that was prepared.

## What to expect

We will answer as soon as we can, tell you whether we agree it is a problem, and keep you
updated while we fix it. We will credit you in the release notes unless you prefer not to
be named.

## Supported versions

Only the latest release of each package receives fixes. The packages are at 0.x and the
API may change between releases.
