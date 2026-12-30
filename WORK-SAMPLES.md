# Engineering work samples

[Back to profile](README.md) · [Engineering portfolio](https://engineering.medienvommond.de/)

Choose a sample based on what you want to review. The case studies are in German. The repositories include runnable examples and documentation.

## Engineering judgment

- **Backend and review · [Audit Evidence API](https://engineering.medienvommond.de/projects/audit-evidence-api/)**  
  Start with the architecture and reviews. The initial review found that the hash depended on a non-normalized representation. The fix validates and normalizes fields before hashing, with regression tests added during review. The documented scope is a locally tested prototype using synthetic data.
- **Agent workflows · [NemoHermes](https://engineering.medienvommond.de/projects/nemohermes/)**  
  Follow the approval, isolated execution, and independent verification of a candidate change. The case study includes an unsuccessful execution and records the final full gate as blocked. [Evidence index](https://engineering.medienvommond.de/evidence/)
- **Release automation · [Systembrief](https://github.com/d0npedro/systembrief/blob/main/docs/creation-process.md)**  
  Compare the produced and released states. The public workflow documents when private YouTube uploads and draft articles become public. For a small implementation of the approval pattern, run `node --test` in the [four-lane pipeline demo](https://github.com/d0npedro/four-lane-pipeline-demo). Its tests cover release refusal before approval and idempotent retries.

## Run or inspect the code

| Sample | What to try | What it demonstrates |
| --- | --- | --- |
| [Agent Collective](https://github.com/d0npedro/multi-agent) | Open the [demo](https://multi-agent-six-murex.vercel.app/). While paused, queue an agent failure and click **Step** to apply it. In a clone, run `npm ci` and `npm test` with Node.js 22. | A deterministic simulation separated from the UI. [Engine tests](https://github.com/d0npedro/multi-agent/blob/main/src/sim/engine.test.ts) · [CI](https://github.com/d0npedro/multi-agent/actions/workflows/ci.yml) |
| [Graph-Mastermind](https://github.com/d0npedro/graph-mastermind) | Search for `runtime` in the [live graph](https://graph-mastermind.vercel.app/). From `graph-explorer/`, run `npm ci` and `npm test` with Node.js 20. | Graph validation, search, camera behavior, and rendering are covered by focused tests. [Graph code and tests](https://github.com/d0npedro/graph-mastermind/tree/main/graph-explorer/src/graph) · [CI](https://github.com/d0npedro/graph-mastermind/actions/workflows/ci.yml) |
| [CrisperWhisper Timestamps](https://github.com/d0npedro/transcription/tree/main/examples) | From the repository root, run the standard-library Python example below. | A downstream consumer can read both a timestamped track and an instrumental track from a checked-in fixture. This checks the handoff format. |
| [Status ledger](https://github.com/d0npedro/status-ledger-pattern-demo) | Run `node cli.js --drift` or `node --test` in a clone. | A mocked service check produces a readable report and distinguishes drift from a missing observation. |

```sh
python examples/03-handoff-consumer/consume_handoff.py "examples/02-album-layout/mock-project/06 Timestamps/handoff.json"
```

[Contact on LinkedIn](https://www.linkedin.com/in/peter-henrichs/)
