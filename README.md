# FSAE Transient Lap Time Simulation

An object-oriented MATLAB lap-time simulation for FSAE vehicles. This
repository — **lts**, the *main integration repository* — assembles the
department component repositories into a complete vehicle and runs the
transient simulation loop through `lts.simulation.Simulator`. Each
department's model lives in its own repository; this page only tells you
where to go.

## Quick start

```bash
git clone --recurse-submodules https://github.com/nusfsae/lts.git
```

```matlab
addpath('src')
lts.app.run_simulation          % writes exports/motec_<track>_<car>_<time>.csv/.ld
```

Full environment setup (MATLAB version, tire data, Python tooling):
[Setup: the initial car model](https://nusfsae.github.io/docs/lts/getting-started/setup/) and [Requirements](https://nusfsae.github.io/docs/lts/main-simulation/overview/#requirements).

## Where to go

| You want to... | Go to |
|---|---|
| Set up the environment and run your first simulation | [Setup: the initial car model](https://nusfsae.github.io/docs/lts/getting-started/setup/) · [Bootstrap and tests](https://nusfsae.github.io/docs/lts/getting-started/bootstrap-and-tests/) |
| Take department data to a design decision | [Example workflow](https://nusfsae.github.io/docs/lts/workflow-governance/example-workflow/) · [Department workflow](https://nusfsae.github.io/docs/lts/workflow-governance/department-workflow/) |
| Change the aero / suspension / powertrain / chassis model | Your department's own repository (`lts-aero`, `lts-suspension`, `lts-powertrain`, `lts-chassis`) — overview: [Repositories & Sync](https://nusfsae.github.io/docs/lts/repos-contracts/repos/) |
| Add or change shared helper code | `lts-kit` — ask the integration lead first ([Repositories & Sync](https://nusfsae.github.io/docs/lts/repos-contracts/repos/)) |
| Contribute code or report a problem | [CONTRIBUTING.md](CONTRIBUTING.md) — written for first-time contributors, no git experience needed |
| Understand how the repositories stay in sync | [Repositories & Sync](https://nusfsae.github.io/docs/lts/repos-contracts/repos/) |
| Understand the simulation itself | [Overview & Architecture](https://nusfsae.github.io/docs/lts/main-simulation/overview/) · [Simulation Loop](https://nusfsae.github.io/docs/lts/main-simulation/simulation-loop/) · [Physics Flow](https://nusfsae.github.io/docs/lts/main-simulation/physics-flow/) · [Class Diagram](https://nusfsae.github.io/docs/lts/main-simulation/class-diagram/) |
| Work with real MoTeC logs (replay, tuning) | [Correlation Replay](https://nusfsae.github.io/docs/lts/correlation/replay/) |
| Make a governed design prediction | [Governed Prediction](https://nusfsae.github.io/docs/lts/workflow-governance/governed-prediction/) |
| Add or update a track | [Tracks](https://nusfsae.github.io/docs/lts/getting-started/tracks/) |
| See how data flows into the models | [Data Ingestion](https://nusfsae.github.io/docs/lts/main-simulation/data-ingestion/) |
| Why the repositories were split — engineering record and contracts | [Repository Split Plan & Decision Log](https://nusfsae.github.io/docs/lts/workflow-governance/decision-log/) · [Component Contracts](https://nusfsae.github.io/docs/lts/repos-contracts/contracts/) |

The component repositories are mounted inside this one at their original
paths (`src/+lts/+util`, `src/+lts/+components/+Aero`, ...), so `addpath('src')`
works unchanged — you never edit those folders here; see
[Repositories & Sync](https://nusfsae.github.io/docs/lts/repos-contracts/repos/).

## Documentation site

All guides and reference documentation live at [nusfsae.github.io/docs/lts](https://nusfsae.github.io/docs/lts/) (source repository: [`nusfsae/docs`](https://github.com/nusfsae/docs)).

## License

MIT — see [LICENSE](LICENSE).
