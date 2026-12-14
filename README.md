## Surakiart Yasaka

SDET. I build the tooling around testing — who can run what, where the result goes,
and how you reproduce a failure later.

Everything lives on **[testbydesign.dev](https://testbydesign.dev)**, with the reasoning written next to the code.

- **[playwright-run-dashboard](https://github.com/roasted-banana/playwright-run-dashboard)** · [live](https://runs.testbydesign.dev) — self-service test runs with role-based access; the demo role can never trigger a real run
- **[playwright-api-automation-patterns](https://github.com/roasted-banana/playwright-api-automation-patterns)** — one API suite built two ways, 111 tests each, verified by mutation
- **[playwright-ui-automation-patterns](https://github.com/roasted-banana/playwright-ui-automation-patterns)** — two answers to "where should page knowledge live?", held to the same 20 journeys
- **[paygate-sandbox](https://github.com/roasted-banana/paygate-sandbox)** · [live](https://paygate-sandbox.vercel.app) — emulates 2C2P and Omise to force declines, duplicate webhooks and timeouts on demand

Favourite finding: removing the status-code check from a shared assertion helper left every test passing — in both styles.

[LinkedIn](https://www.linkedin.com/in/surakiartysk/) · [Email](mailto:surakiart.ysk@gmail.com)
