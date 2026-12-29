### Hi, I'm Dan. I make other people's systems work with yours: healthcare integrations, payments and legacy modernization.

I rebuild problems from my employer work, which can't be shown, as small public projects with a spec, written decisions, tests and CI. Synthetic data and test mode throughout. Built with Claude Code, one slice per pull request; the pull requests say what went wrong.

**Payments**
- **Holdfast**: real-time auctions where a bid counts only once a Stripe test-mode hold covers it, built twice behind one page
  - [TypeScript](https://holdfast-web-production-9f4b6a45.up.railway.app) · [code](https://github.com/djwirz/holdfast): a row lock, an outbox, a reconciler
  - [Elixir/OTP](https://holdfast-web-production-aa99a8ad.up.railway.app) · [code](https://github.com/djwirz/holdfast-ex): a process per auction, an append-only event log
  - [The comparison](https://bid-storm.pages.dev/comparison) · [code](https://github.com/djwirz/bid-storm): `bid-storm` records both from outside and claims no winner

**Healthcare integrations**
- [FHIR over MCP](https://djwirz.withered-smoke-b9b4.workers.dev/work/fhir-over-mcp/): a read-only, patient-scoped MCP server over synthetic FHIR data, with an eval suite that checks every claim in an agent's structured answer · [code](https://github.com/djwirz/fhir-over-mcp)
- [Respiratory view](https://djwirz.withered-smoke-b9b4.workers.dev/work/respiratory-view/): a SMART on FHIR app showing inhaler use, with confirmed, provisional and not-known days drawn differently and an AI summary measured by evals; runs locally, no hosted demo · [code](https://github.com/djwirz/respiratory-view)
- [Coverage Check](https://djwirz.withered-smoke-b9b4.workers.dev/work/coverage-check/): bulk insurance eligibility checks against a rate-limited, unreliable mock payer, with FHIR results, on Kubernetes · [code](https://github.com/djwirz/coverage-check)

**Keeping integrations running**
- [Token Keeper](https://djwirz.withered-smoke-b9b4.workers.dev/work/token-keeper/): keeps third-party account connections alive: OAuth tokens refreshed and re-verified on a schedule, state reported through one signed webhook · [code](https://github.com/djwirz/token-keeper)

**Shared by the projects above**
- [late-sync](https://djwirz.withered-smoke-b9b4.workers.dev/work/late-sync/): turns synthetic inhaler sensor data that arrives late, out of order or twice into adherence that says how sure it is (v1.0.0) · [code](https://github.com/djwirz/late-sync)
- [synthetic-cohort](https://github.com/djwirz/synthetic-cohort): one byte-reproducible set of synthetic patients and made-up coverage (data, not a service; v0.3.0)
- [parts-bin](https://djwirz.github.io/parts-bin/): design tokens and web components for my own projects, on npm; most components are still prototypes · [code](https://github.com/djwirz/parts-bin)

**On the workbench** (made for their own sake; [more](https://djwirz.withered-smoke-b9b4.workers.dev/workbench/))
- [cartkit](https://djwirz.github.io/cartkit/): homemade programs for the original Nintendo (NES) in 6502 assembly, with recordings: a [spaceship you can fly](https://djwirz.github.io/cartkit/) (no goal yet), a [golf course that mows itself](https://djwirz.github.io/cartkit/mower.html) and a [backyard fire whose smoke drifts next door](https://djwirz.github.io/cartkit/backyard.html); run in an emulator, not on real hardware · [code](https://github.com/djwirz/cartkit)
- [Crapless](https://crapless.onrender.com): a crapless craps table to share with friends by link, play money only; slow to wake · [code](https://github.com/djwirz/crapless)
- [moonclock](https://djwirz.github.io/moonclock/): a browser simulator of a wall clock with a glowing moon and a 24-hour sunrise and sunset dial; the physical clock isn't started · [code](https://github.com/djwirz/moonclock)
- [rack-clock](https://djwirz.github.io/rack-clock/): a scoreboard for 8-ball you prop on the pool rail; works offline · [code](https://github.com/djwirz/rack-clock). Its rules and brackets are two small npm packages, [pool-match](https://github.com/djwirz/pool-match) and [bracket-engine](https://github.com/djwirz/bracket-engine)

**How I work:** spec first, one thin slice per PR, tests in CI, decisions written down. [More](https://djwirz.withered-smoke-b9b4.workers.dev/how-i-build/)

**Find me:** Eau Claire, WI · remote · djwirz@gmail.com · [Portfolio](https://djwirz.withered-smoke-b9b4.workers.dev) · [Résumé](https://djwirz.withered-smoke-b9b4.workers.dev/resume/) · [LinkedIn](https://www.linkedin.com/in/djwirz)
