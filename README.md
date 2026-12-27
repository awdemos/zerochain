# zerochain

<!-- product-intro-video -->
<a href="https://github.com/awdemos/zerochain/releases/download/intro-video/awdemos-zerochain-intro.mp4?v=3"><img src="https://github.com/awdemos/zerochain/releases/download/intro-video/awdemos-zerochain-preview.gif?v=3" alt="Zerochain intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/zerochain/releases/download/intro-video/awdemos-zerochain-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/zerochain/releases/download/intro-video/awdemos-zerochain-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Multi-agent orchestration where the filesystem is the shared state. A workflow is a directory of numbered stage folders, each stage reads its inputs, calls a language model, and writes its result to disk for the next stage to pick up.

[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Zero Unsafe](https://img.shields.io/badge/Zero%20Unsafe-✓-success?style=for-the-badge)]()

## What it does

- **Stages are directories.** A workflow is a set of `NN_name/` folders. Each one holds a `CONTEXT.md` prompt, an `input/` directory, and an `output/` directory. State passes between stages through files and symlinks, so you can read a run with `ls` and `cat`.
- **An agent is a stage.** There is no separate `Agent` type in this codebase. A multi-agent workflow is a pipeline of stages, each with its own prompt and output.
- **Runs are recorded in a contribution graph.** Every run appends typed records (`setup`, `result`, `insight`, `hypothesis`, `verification`, `report`) as content-addressed markdown files that name the records they build on. Each publish is committed into a jujutsu (jj) repository inside the workspace, so the history can be reviewed, replayed, or rolled back with `jj log` and `jj undo`.
- **State lives in files by default.** The message broker (`crates/zerochain-broker`), the HTTP daemon, and the Kubernetes manifests are optional add-ons, not part of the default local workflow.

## Requirements

To build and run the CLI:

- A Rust toolchain. The workspace uses edition 2021 and `.cargo/config.toml` is checked in.
- An OpenAI-compatible API endpoint and its key in `OPENAI_API_KEY`.

Optional, depending on what you use:

- Docker, to build the `zerochaind` container image.
- Dagger, for the local CI pipeline in the `Makefile`.
- jj, if you want the audit trail and operation log described below.
- Btrfs, for subvolume isolation of workflows and stages.
- NATS and MinIO, for the Kubernetes deployment under `k8s/`.

## Quick start

```bash
git clone https://github.com/awdemos/zerochain.git
cd zerochain

cargo build --release --workspace

export OPENAI_API_KEY="sk-..."

# Create a workflow, then run its next pending stage
./target/release/zerochain init --name my-task
./target/release/zerochain run my-task
./target/release/zerochain status my-task
```

`init` creates the workflow directory. Stages come from the template you point it at, or from the built-in templates under `templates/` (`code-review`, `docs`, `implement`), each of which is a set of numbered stage directories with a `template.toml` and a `CONTEXT.md` per stage. After a run, the stage result is written to `output/result.md` and the run is committed to the workspace graph.

## CLI

```bash
# Initialize a workflow from a task file
./target/release/zerochain init --name my-task --path ./task.md

# Run the next pending stage, or one specific stage
./target/release/zerochain run my-task
./target/release/zerochain run my-task --stage 02_design

# Inspect
./target/release/zerochain status my-task
./target/release/zerochain list

# Approve a stage that is waiting for human review
./target/release/zerochain approve my-task 03_review
```

## Contribution graph

Every `init` publishes a `setup` record. Stages marked `index_output: true` publish `result` records chained to the workflow's lineage, carrying the stage metric and content-addressed `b3:` artifact references. Agents can publish `insight`, `hypothesis`, and `verification` records mid-run with the `contribute`, `verify`, and `graph_query` tools.

Records are stored under `.zerochain/graph/contributions/` as markdown files named `c-<hash>`, where the hash is a Blake3 digest of the content (CID, content identifier). Each record names its parents, so any claim traces back to the artifacts that produced it. A `verification` names one target and a verdict of `confirmed`, `partial`, or `failed`; the newest verdict from a given verifier supersedes their earlier ones at query time, and both stay in the history.

```console
$ zerochain init --name smoke-test
initialized workflow: smoke-test

$ zerochain contribute --type insight --body "bigram priors beat slice-copying" --parent c-aad12a1bb2ebeae0
published contribution: c-2e61ccec49628abb

$ zerochain verify c-aad12a1bb2ebeae0 --verdict confirmed --body "reproduced on this machine"
published verification: c-c0535472edc70aca

$ zerochain graph --view recent
c-c0535472edc70aca  verification  human:a           reproduced on this machine
c-2e61ccec49628abb  insight       human:a           bigram priors beat slice-copying
c-aad12a1bb2ebeae0  setup         zerochain/0.2.0   smoke-test

$ cd workspace && jj log --limit 3
○  graph: verification c-c0535472edc70aca
○  graph: insight c-2e61ccec49628abb
○  graph: setup c-aad12a1bb2ebeae0
```

The graph lives in the workspace's own jj repository, which is initialized on the first `zerochain init`.

```bash
# Chain a new workflow onto prior contributions
zerochain init --name run-2 --parent c-9f3a21c7d4e8b601

# Human surfaces, recorded as human:$USER
zerochain contribute --type insight --body "donor ensembling helps" --parent c-9f3a21c7d4e8b601
zerochain verify c-9f3a21c7d4e8b601 --verdict confirmed --body "reproduced on H100"
zerochain graph --view leaders
```

Available `--view` values: `recent`, `leaves`, `open_hypotheses`, `unverified`, `negative`, `leaders`.

Stage outputs can carry a metric in their `CONTEXT.md` YAML frontmatter (the key/value block at the top of the file), for example `metric: {name: bpb, value: 1.899, direction: lower}`. The engine attaches it to the `result` record.

## LLM tools

A stage can be given tools the model may call mid-run, with results fed back into the conversation for a bounded number of iterations. Enable them in the stage's `CONTEXT.md` frontmatter:

```yaml
---
tools: [read_file, write_file, shell, contribute, verify, graph_query]
tool_loop_max_iterations: 8
---
```

| Tool | What it does |
|------|--------------|
| `read_file` / `write_file` | Read and write files inside the workflow workspace |
| `shell` | Run a shell command |
| `http` | Make an HTTP request |
| `memory_store` / `memory_query` | Store chunks and search vector memory semantically |
| `contribute` / `verify` / `graph_query` | Publish and query contribution graph records |

Tools are registered in `zerochain-tools`. The engine passes workflow context (workspace paths, graph lineage, actor) into every call.

## Workflow graphs and loops

Every workflow is modeled as an explicit execution graph: stages are nodes, ordering and dataflow are edges. For the common case the graph is derived from `NN_name/` directory ordering, but the internal model is typed and testable.

A stage can be declared as a `Loop` node with a bounded body. The loop ends when the body writes a control record as the first line of `output/result.md`:

- `zerochain.control.v1.return`: loop succeeds with the current iteration's output
- `zerochain.control.v1.escalate`: loop stops and the workflow continues past it
- `zerochain.control.v1.fail`: loop fails
- `zerochain.control.v1.await`: loop pauses for human approval

Loops are built in code through the `WorkflowGraph` API rather than through a directory layout:

```rust
use zerochain_core::graph::{WorkflowGraph, LoopExhaustion};
use zerochain_core::stage::StageId;

let mut graph = WorkflowGraph::new();
let body = graph.add_stage(StageId::parse("02_review").unwrap());
graph.add_loop(
    StageId::parse("03_review_loop").unwrap(),
    body,
    5,
    LoopExhaustion::Fail,
).unwrap();
```

Arbitrary directed acyclic graphs work the same way, by adding stages and declaring dependencies:

```rust
let spec = graph.add_stage(StageId::parse("00_spec").unwrap());
let analyze = graph.add_stage(StageId::parse("01_analyze").unwrap());
graph.add_dependency(analyze, spec).unwrap();
```

The actor runtime in `zerochain-engine` executes the graph while keeping the filesystem-native state model unchanged.

## Container (zerochaind)

`zerochaind` runs the same engine behind an HTTP API.

```bash
docker build -t zerochaind .
docker run -d \
  -p 8080:8080 \
  -e OPENAI_API_KEY="sk-..." \
  -v zerochain-data:/workspace \
  zerochaind
```

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/workflows` | Initialize workflow |
| `POST` | `/v1/workflows/{id}/run` | Run next pending stage |
| `GET` | `/v1/workflows/{id}` | Workflow status |
| `GET` | `/v1/workflows/{id}/output/{stage}` | Read result |
| `GET` | `/v1/workflows/{id}/subvolumes` | List Btrfs subvolumes (Btrfs only) |
| `GET` | `/v1/workflows/{id}/export-okf?output=<dir>` | Export workflow as an OKF v0.2 bundle |
| `GET` | `/v1/graph` | Query the contribution graph (views, tags, actors, metric filters) |
| `POST` | `/v1/graph/contributions` | Publish a contribution |
| `POST` | `/v1/graph/verifications` | Publish a verification against a target contribution |

Graph endpoints sit behind the daemon's bearer token auth.

## Btrfs stage isolation

On Btrfs, zerochain can create a workflow root or each stage as a subvolume (a Btrfs snapshot unit that can be created and rolled back independently).

```bash
# Workflow root is a subvolume; stages are plain directories inside it.
ZEROCHAIN_BTRFS_SUBVOLUME_MODE=workflow zerochaind

# Workflow root and every stage are independent subvolumes.
ZEROCHAIN_BTRFS_SUBVOLUME_MODE=stage zerochaind
```

The effective mode is written to `{workflow_root}/.subvolume-mode` when the workflow is created, so the workflow keeps its isolation semantics if the environment variable changes later. `GET /v1/workflows/{id}/subvolumes` lists them.

## Open Knowledge Format (OKF) v0.2

Each stage's `output/result.md` carries YAML frontmatter (`type`, `generated`, `status`) so downstream tools can read provenance without parsing zerochain internals.

```bash
zerochain export-okf my-task --output ./my-task-okf
```

The bundle contains `index.md` (workflow-level concept with a stage manifest), `concepts/*.md` (each stage's result), and `log.md` (stage status log). Override the default actor string (`zerochain/<version>`) with `ZEROCHAIN_OKF_ACTOR`.

## Crate layout

Workspace version is 0.2.0.

| Crate | Purpose |
|-------|---------|
| `zerochain-cas` | Blake3 content-addressed storage with atomic writes |
| `zerochain-fs` | Copy-on-write filesystem, advisory locks, Btrfs subvolumes |
| `zerochain-llm` | Provider-agnostic LLM backend with per-model profiles |
| `zerochain-core` | Workflow and stage model, execution graph, Lua config, jj integration, frontmatter, OKF |
| `zerochain-memory` | Vector memory and semantic search, plus contribution graph records, store, index, embeddings |
| `zerochain-tools` | Tool registry with file, shell, HTTP, memory, and graph tools |
| `zerochain-engine` | Actor runtime: stage execution, LLM driver, tool loop, registry |
| `zerochain-broker` | Optional message broker abstraction for cross-pod communication |
| `zerochain-error` | Shared error types |
| `zerochain-daemon` | CLI binary (`zerochain`) |
| `zerochain-server` | HTTP daemon (`zerochaind`) |

## Implementation notes

- **Content-addressed storage.** Artifacts are stored by Blake3 hash, so identity comes from content rather than filename.
- **Copy-on-write snapshots.** Each stage gets a copy-on-write snapshot of the previous stage's output: the new copy shares unchanged blocks with the original until it writes.
- **LLM config from content hash.** `LLMConfig::deterministic()` derives a seed from the content CID, so a run is reproducible given the same provider and settings. Model output itself is not guaranteed to be identical.
- **Locking.** Writes are atomic and advisory locks are tracked by PID, so a stale lock from a killed process can be detected and cleared.
- **Lua stage config.** A stage can be configured with `CONTEXT.lua` instead of YAML frontmatter, and can define sandboxed `on_validate` and `on_complete` hooks, for example to skip a stage based on upstream output.
- **Safe Rust.** No `unsafe` blocks; async I/O through tokio.

## Developed with jj

The project is developed with [jj](https://github.com/martinvonz/jj), which treats the working copy as a commit and keeps an immutable operation log. Git is used as the wire protocol; jj is the local workflow. The two are compatible.

```bash
jj diff
jj describe -m "feat: add stage isolation"
jj new
jj op log
```

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full workflow.

## Local CI with Dagger

CI runs locally through [Dagger](https://dagger.io/), a tool that runs build pipelines as containers. The `Makefile` wraps the module in `.dagger/`.

```bash
make ci      # lint, test, build
make lint
make test
make build
make docker  # writes zerochaind-image.tar
make clean
```

The raw Dagger calls:

```bash
dagger call all --source=. --progress=plain
dagger call lint --source=. --progress=plain
dagger call test --source=. --progress=plain
dagger call build --source=.
dagger call docker --source=. -o zerochaind-image.tar
```

## Roadmap

- [ ] Chainguard container execution for stage isolation
- [x] Btrfs copy-on-write snapshots
- [ ] OpenCode TypeScript plugin (source present in `plugins/zerochain-opencode`)
- [x] Dagger CI module
- [x] Template registry for common workflow patterns
- [x] Collective contribution graph

## Where to look next

- `templates/`: example workflows, `code-review`, `docs`, `implement`
- `k8s/`: Kubernetes manifests for the daemon, NATS, and MinIO
- `docker-compose.yml`: local container setup
- `container/entrypoint.sh`: container entrypoint
- `docs/superpowers/`: design specs and plans
- `AGENTS.md`, `CONTRIBUTING.md`: contributor guidance

## License

MIT. See [LICENSE](./LICENSE).
