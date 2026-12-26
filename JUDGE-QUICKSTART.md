# T.A.C.E — judge quick start

T.A.C.E is a prototype for education coordinators. Its demonstration uses synthetic learner data and a deliberately planted scheduling conflict. It has not established a measured improvement in learner outcomes or coordinator time. Do not enter real learner or personal data.

## Watch first

Demo: https://www.loom.com/share/64b892caa03446e0852f329a569231ce
Source branch: https://github.com/LethaboMH14/T.A.C.E/tree/feat/mission-engine

## Run the code-only demo locally

Requirements: Node.js 22.13 or newer, npm, and an internet connection to install locked dependencies. From the repository root:

```sh
npm ci
npm run demo:inject_overlap
```

The scenario intentionally plants a mentor double-booking; the reviewer detects it, repair updates the schedule, and the reviewer checks it again. No model API key is required for the default demo profile. Other scenarios: `npm run demo:baseline`, `npm run demo:report_only`, `npm run demo:inject_wrong_aggregate`, `npm run demo:mentor_unavailable`, and `npm run demo:missing_source`.

## Run Mission Studio locally

```sh
npm ci
cd apps/studio
npm ci
npm run build
cd ../..
npm run studio
```

Open http://localhost:4173. The Studio is a local demonstration server. Its authentication depends on the LMS configuration and may be disabled without it: do not expose this local server directly to the internet. The original Supabase schema and RPC SQL are not included in the repository, so a fresh live-class backend cannot be recreated from this ZIP alone. Optional model providers and notifications require separate configuration; notifications should remain off for the demonstration.

## Verify

```sh
npm test
```

See README.md for detailed architecture, scenario evidence, dependencies, limitations and historical measurements. A public hosted Mission Studio has not been verified for this submission.

