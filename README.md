### Hi, I'm Dan. I make other people's systems work with yours: healthcare integrations, payments and legacy modernization.

**What I've shipped**
- **Holdfast**: real-time auctions where a bid counts only once a Stripe test-mode hold covers it, built twice behind one page
  - [TypeScript](https://holdfast-web-production-9f4b6a45.up.railway.app) · [code](https://github.com/djwirz/holdfast): a row lock, an outbox, a reconciler
  - [Elixir/OTP](https://holdfast-web-production-aa99a8ad.up.railway.app) · [code](https://github.com/djwirz/holdfast-ex): a process per auction, an append-only event log
  - [The comparison](https://bid-storm.pages.dev/comparison) · [code](https://github.com/djwirz/bid-storm): `bid-storm` records both from outside and claims no winner
- [Token Keeper](https://djwirz.withered-smoke-b9b4.workers.dev/work/token-keeper/): keeps third-party account connections alive: OAuth tokens refreshed and re-verified on a schedule, state reported through one signed webhook · [code](https://github.com/djwirz/token-keeper)
- [FHIR over MCP](https://djwirz.withered-smoke-b9b4.workers.dev/work/fhir-over-mcp/): a read-only, patient-scoped MCP server over synthetic FHIR data, with an eval suite that checks every claim in an agent's structured answer · [code](https://github.com/djwirz/fhir-over-mcp)
- [Coverage Check](https://djwirz.withered-smoke-b9b4.workers.dev/work/coverage-check/): bulk insurance eligibility checks against a rate-limited, unreliable mock payer, with FHIR results, on Kubernetes · [code](https://github.com/djwirz/coverage-check)
- [synthetic-cohort](https://github.com/djwirz/synthetic-cohort): one byte-reproducible set of synthetic patients and made-up coverage, for FHIR over MCP and Coverage Check to share (data, not a service; released as v0.2.0)
- [late-sync](https://djwirz.withered-smoke-b9b4.workers.dev/work/late-sync/): turns synthetic inhaler sensor data that arrives late, out of order or twice into adherence that says how sure it is · [code](https://github.com/djwirz/late-sync)
- [Respiratory view](https://djwirz.withered-smoke-b9b4.workers.dev/work/respiratory-view/): a SMART on FHIR app showing inhaler use, with confirmed, provisional and not-known days drawn differently, and an AI summary measured by evals · [code](https://github.com/djwirz/respiratory-view)

**On the workbench** (side projects, [more](https://djwirz.withered-smoke-b9b4.workers.dev/workbench/))
- [Crapless](https://crapless.onrender.com): a crapless craps table to share with friends by link, play money only · [code](https://github.com/djwirz/crapless)
- [moonclock](https://djwirz.github.io/moonclock/): a browser simulator of a wall clock with a glowing moon and a 24-hour sunrise and sunset dial; the physical clock isn't started · [code](https://github.com/djwirz/moonclock)

**How I work:** spec first, one thin slice per PR, tests in CI, decisions written down. [More](https://djwirz.withered-smoke-b9b4.workers.dev/how-i-build/)

**Find me:** Eau Claire, WI · remote · djwirz@gmail.com · [Portfolio](https://djwirz.withered-smoke-b9b4.workers.dev) · [Résumé](https://djwirz.withered-smoke-b9b4.workers.dev/resume/) · [LinkedIn](https://www.linkedin.com/in/djwirz)
