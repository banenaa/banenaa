QA engineer / SDET. I build the tooling around testing — who can run what, where the result goes,
and how you reproduce a failure later.

Everything lives on **[testbydesign.dev](https://testbydesign.dev)**, with the reasoning written next to the code.

- **[playwright-run-dashboard](https://github.com/banenaa/playwright-run-dashboard)** · [live](https://runs.testbydesign.dev) — self-service test runs as a demo: each visitor gets a sandbox where roles and an admin page really work; their runs are simulated, the suites' daily CI runs are real
- **[playwright-api-automation-patterns](https://github.com/banenaa/playwright-api-automation-patterns)** — one API suite built two ways, 118 tests each, verified by mutation
- **[playwright-ui-automation-patterns](https://github.com/banenaa/playwright-ui-automation-patterns)** — two answers to "where should page knowledge live?", held to the same 20 journeys
- **[paygate-sandbox](https://github.com/banenaa/paygate-sandbox)** · [live](https://paygate-sandbox.vercel.app) — emulates 2C2P and Omise to force declines, duplicate webhooks and timeouts on demand
- **[partner-conformance-suite](https://github.com/banenaa/partner-conformance-suite)** · [live](https://conformance-api.surakiart-ysk.workers.dev) — checks that a partner implements an API correctly: signed requests in, a verdict per case out, against a sample partner with one bug in each version

Favourite finding: a shared assertion helper's status-code check could be a no-op with every test still green — so the helper now has tests of its own.
