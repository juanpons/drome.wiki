# Concepts and manifests

## The big picture

You **declare** what you want in manifests. drome **admits** each one, checking it against the
schema, your project and your policies, and refuses it with every reason if it can't honour
it. An admitted job **runs** as a graph of nodes, and drome **records** every step in the job's
log. Status, lineage, receipts and reports are all read from that log.

```
manifests ──apply──► admission ──► job log ──► runner ──► units (containers)
                         │                        │            │
                    refused, with              questions   model gateway ─► model servers
                    every reason               (inbox)     tool proxy ────► MCP tools
```

## Core concepts

### Owner, projects and members

- **The owner** runs drome and holds the most authority. The owner declares Projects, writes the
  `shared` project, approves outside models and tools, and is the default approver.
- **A project** owns objects. Names are unique within a project, and no read crosses a project
  boundary except through a declared export.
- **`shared`** holds objects every project can read, named as `shared/<name>`.
- **Members** of a project are Unix users, each listed with the kinds they may declare and the
  tools their jobs may use.

### Jobs and nodes

A **job** is one graph to run. It has:

- **nodes**, the steps
- a **result**, the node whose output the job delivers
- an **acceptance contract** (`accepts`), which decides whether that result is accepted
- a **budget**: a cost cap in US dollars and a deadline in seconds

A **node** is one step, of one of three kinds:

- **`executes: agent`**: a model inside drome's agent loop, given `instructions`, optional
  `skills` and a `task`.
- **`executes: program`**: a container image and a command, with no model. The program reads
  its inputs with `drome-input list` and `drome-input read <name>`, and hands over its final
  answer with `drome-output answer <file>`: drome keeps the latest one and hands it over when the
  program exits 0. It writes working files under `/work`, not `/tmp`.
- **`executes: append`** with `appendsTo: <dataset>`: no unit at all. drome appends the node's
  inputs to the Dataset by reference, in one append, and the node's output is
  `{"dataset", "version", "items"}`. It declares no image, model, tools or task.

Each node is also one of these:

- **A derivation** (the default) computes something and can safely run again.
- **An effect** (`touches: effect`) changes the world: an acting tool, an append to a Dataset,
  an export, a registration. Each act happens at most once. When drome can't tell whether an
  act happened, it asks a person instead of guessing.

### Edges, artifacts and the store

- **Edges.** A node reads other nodes' outputs through `inputs: [{ from: <node> }]`, or one of
  their named outputs through `{ from: <node>, output: <name> }`. These are the graph's edges. A
  node starts once all its inputs are published.
- **Artifacts.** Every output is an artifact, stored by content. Its reference is its SHA-256
  digest, and it never changes after it is stored.
- **Publishing.** A node's output becomes readable only once it is **published**, which means
  its output contract has passed. The node that produced it can't publish it itself.
- **Named outputs.** A node may emit several things beside its final answer, such as code and
  its tests, declared as `outputs: [{ name, file, checks, labels }]`. Every one is required; each is
  judged by its own `checks`, and all are published together with the final answer, or none is. An
  agent hands one over with `drome_publish`, a program with `drome-output <name> <file>`. A named
  output is kept beyond the job only by an effect node that reads it and appends it to a Dataset.
- **Staleness.** When an output is replaced, every node that read the old one is handled by its
  `staleness` policy: `re-derive` (the default), `continue` or `discard`. An effect that has
  already acted is never re-run.

### Contracts and checks

- **Output contract** (`output`). Every node has one. drome checks it outside the producer, in a
  container of its own, before anything else can read the output. The contract's `strength`
  is one of:
  - `schema`: a JSON Schema
  - `invariants`: cheap Checks
  - `executable`: Checks that run the output, such as tests
- **Check.** Either a program in a container (`runs`), which reads the output at
  `/run/drome/output` and exits 0 to pass, 1 to fail, or 2 for undecided, with no network and no
  socket; or a **call** of a Tool (`call`), which drome makes itself, sending the output and any
  cases as artifacts and reading a verdict back. drome has two built-in Checks:
  `drome/nonempty` and `drome/json`.
- **Acceptance contract** (`accepts`). It is applied to the job's result in this order:
  deterministic `checks` first, then a `judge` model on what they leave undecided, then a
  `person` on what the judge leaves. It is **sealed** at admission: nothing the job does can
  change it, and re-applying the job can't either.
  - A Check used for acceptance or in a fuse must declare how often it is wrong
    (`falsePositiveRate`, `validatedCandidates`).
  - A judge without a measured rate never has the last word: a person follows it.

### Attempts, failures and recovery

Each run of a node is an **attempt**, in a fresh container that is thrown away afterwards. When
an attempt fails, drome records exactly one of seven failure classes, with its evidence, and
recovers by that class:

| Class | Example | Recovery |
|---|---|---|
| `transient` | dropped connection, rate limit, timeout, a 5xx from the server, a container that failed to start | retry the same model, with backoff (`recovery.transient`) |
| `capability` | output failed its contract, response cut at `maxTokens` | move to the next model in `recovery.capability.pool`, never the same one; then a person |
| `policy` | approval denied, a 4xx from the server, an untrusted TLS certificate | never retried: the node fails |
| `underspecified` | the task can't be done as given | blocks with a question |
| `upstream` | an input is wrong (`drome_complain`) | the question names the producer, which can be re-derived |
| `budget` | the node's cost cap, or a run-time or memory limit | no call past the cap; blocks |
| `loop` | the same call repeated past the threshold | the attempt ends; the node blocks |

With `seeFailure: true`, the next attempt is told why the last one failed, including what the
check printed. When the pool or the escalation cap runs out, drome asks a person, with the options
`retry` and `fail`. `retry` starts a new attempt under the job as it then is, so fix the cause first:
change the job's file and apply it again while the job runs (only its nodes may change), then answer
`retry`. Don't cancel a job to fix it.

With `amend: true` (agent nodes only), the next attempt reads the node's last outputs, whole when
they fit, and amends them rather than starting over: after a failed check, a complaint, or an input
that changed, which the attempt is told. With a sandbox Tool, the last named outputs are already at
their files in the new sandbox.

### Questions, requests and approvals

A node that can't go on raises a **question** and **blocks**. Blocking means waiting, not
failing. Questions include:

- requests (see below)

- approvals for acting tools
- concerns raised by a model
- an act whose outcome is unknown
- a declassification
- an exhausted escalation

Each question goes first to the node's `resolver`, if it has one. Then it goes to the scheduling
agent, then to the policy's `approvers`, through the policy's `notify` channel. `inbox` is
drome's own channel: read it with `requests`, respond with `response`. A question unanswered by
its deadline takes the policy's `onExpiry` action (`fail`, `default` or `cancelSubgraph`). An
approval that expires is denied.

**Requests.** A node may ask for what it lacks, such as a file of your project or a fact about
it, by calling `drome_end` with class `request` and `to: session` or `to: owner`. It may add
`expects`, a JSON Schema the response must meet.

- A request is not a failure. No retry or escalation counts it, and the next attempt runs on the
  same model with the response.
- A request to the **session** is offered to the session that drives drome for you. If the
  session doesn't respond within the policy's `questions.agentSeconds`, it passes to you.
- A request to the **owner** comes to you at once.
- The session's response is read as untrusted. The job's report and the result's receipt name
  who responded.

### Labels and the trust boundary

Everything drome stores carries **labels** in three dimensions:

| Dimension | Values | What it controls |
|---|---|---|
| `confidentiality` | `public`, `internal`, `private` with a `principal` | Where content may go |
| `use` | e.g. `outside-provenance`, `evaluation-only` | What content may be used for |
| `integrity` | `trusted`, `untrusted` | Whether content may steer an act without approval |

How labels behave:

- **Computed, never declared.** An output's labels come from everything its attempt read. If you
  read private data, your output is private. Only a `declassify` node, under approval, can
  lower labels.
- **Unlabelled means strictest.** Anything that comes in without labels gets the most
  restrictive ones.
- **Outside.** A Model or Tool marked `outside: true` is beyond your trust boundary. Everything
  it touches carries `outside-provenance`. The owner must approve it, per project, before any
  job can use it.
- **Placement.** A policy's `placement` names which models may see content at each level.
  drome checks it at admission, and again before every model request or tool call leaves a
  container.

### Width, fan-out and the fuse

- **Width.** A node with `width` above 1 runs as several candidate attempts, optionally spread
  across `attemptModels`.
- **Fuse.** Exactly one fuse node reads the candidates and emits one output. It is a cascade:
  checks first, then a judge. Its `mode` is one of:
  - `select`: pick the best candidate
  - `synthesise`: the judge writes a new output from the candidates
  - `firstPass`: take the first candidate that passes and cancel the rest
- **Losers kept.** Losing candidates are kept with the reason they lost.

### Growth

A node declaring `grows: { maxNodes, maxDepth }` may add nodes to its job while it runs, with
the tool `drome_create`. drome admits each new node like a declared one. A new node never has
more authority than the node that created it, and counts against the caps.

### Budget, receipts and reports

- **Budget.** A job's `costCapUsd` and `deadlineSeconds` bound all its nodes together. A node may
  also set `budget.costCapUsd` and `budget.maxTokens` for one response. Projects and Schedules
  have caps per period. A job that runs out is **abandoned**, and it delivers what its result
  node has.
- **Job outcome.** A job ends as one of:
  - `discharged`: its acceptance contract passed, and every node after the result has ended
  - `abandoned`
  - `failed`
  - `cancelled`
- **Nodes after the result.** A node that reads the result, such as an effect that delivers or
  registers it, starts once the result is accepted. The job stays unfinished until those nodes
  end, and their failure fails nothing else: the result stays accepted, and the receipt lists
  each one under `after` with its outcome. The deadline and cost cap still bound them.
- **Receipt.** Every delivered result has one (`artifact` with `receipt: true`). It shows what
  established the result, which checks passed, which models and versions made it, what it
  cost, and **what was not checked**.

### What agents see

An agent's container holds only drome's agent loop. It can reach the world only through drome's
model gateway and tool proxy, and holds no credentials. Besides the tools a node is granted,
the model sees drome's own tools when its node may use them:

| Tool | What it does |
|---|---|
| `drome_end` | End the attempt with a class and a reason: give up, or, with class `request`, ask the session or the owner |
| `drome_concern` | Raise a concern about one of its own tool calls, which becomes a question |
| `drome_complain` | Complain that an input is wrong, which can re-derive its producer |
| `drome_remember` | Keep a note for the rest of the attempt |
| `drome_read` | Read an artifact it may read, by digest |
| `drome_publish` | Hand over one of the node's named outputs: from its `file` in the sandbox, or as `content` |
| `drome_post`, `drome_wait` | Post to the node's Conversations; wait for new posts |
| `drome_append` | Append to the Dataset in `appendsTo` |
| `drome_create` | Add a node to the graph (with `grows`) |
| `drome_export`, `drome_register` | Export to another project; register a Model or Skill version |

An agent's inputs come in its requests. One that is text and fits, beside the instructions and
task, within the node's context budget (by default its Model's window) is given whole, as `drome:
input from <node>, <digest>:` and its content; any other is only named, and the model reads it with
`drome_read`. A Dataset item's line also gives its number and path.

### Defaults

Using drome should be simple, so a job may leave a lot out. Here is the order drome uses to
fill each gap:

1. **Declared defaults.** A Policy, Template or Role named `default`, in your project or else in
   `shared`, applies wherever a job or node names none.
2. **drome's own safe values:**
   - instructions: `Do the task you are given.`
   - output and acceptance contracts: `drome/nonempty`
   - result: the only node
   - question deadline: 3600 s, then `fail`
   - approver: the owner
3. **No default** for a model or a budget. You always declare those.

Admission records every default it used, so nothing is hidden.

## Manifests

Every object has the same shape:

```yaml
apiVersion: drome/v0          # the only version today; no compatibility promise yet
kind: Job                     # one of the 13 kinds below
metadata:
  name: hello                 # lowercase letters, digits, hyphens; unique per kind and project
  version: 1                  # never edited in place: a change is a new version
  project: my-project         # optional; your default project if left out
spec: { ... }
```

Rules that hold for every kind:

- **Several objects per file.** Separate them with `---`.
- **Unknown fields are refused**, never ignored. So is `status`: what drome observes is drome's
  to write.
- **References.** Refer to another object as `name`, `name@3` (pinned) or `shared/name`. An
  unpinned reference is resolved to an exact version at admission and recorded.
- **Money** is in US dollars throughout.

The full schema is `specs/SCHEMA.yaml` in the repository.

### Job

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: summarise, version: 1 }
spec:
  policy: examples                 # optional: Policy "default", else the base policy
  nodes:
    - name: draft
      executes: agent
      model: qwen35-4b-homelab
      instructions: You write short, plain summaries.
      skills: [house-style]
      task: Summarise the input in five bullet points.
      inputs: [{ dataset: reports }]
      output: { strength: executable, checks: [nonempty] }
      recovery:
        transient: { retries: 2, backoffSeconds: 5 }
        capability: { pool: [qwen35-4b-homelab, gpt-oss-20b-groq], maxEscalations: 1 }
        seeFailure: true
      budget: { maxTokens: 2000 }
  result: draft
  accepts: { checks: [nonempty] }
  budget: { costCapUsd: 0.05, deadlineSeconds: 900 }
```

| Job field | |
|---|---|
| `nodes` | The graph |
| `result` | The node whose output is delivered |
| `accepts` | `checks`, `judge`, `judgeMeasured` (`falsePositiveRate`, `measuredCases`), `person` |
| `budget` | `costCapUsd`, `deadlineSeconds` (required, unless the Template gives them) |
| `objective` | `maximise: checksPassed \| speed`, `within: [budget, deadline]`. Required when a node leaves a range open, such as `width: { auto: true, max: 4 }` |
| `policy` | The Policy to run under |
| `template`, `params` | Make the job from a Template |

| Node field | |
|---|---|
| `name`, `executes` | `agent`, `program` (both inferred if left out) or `append`, with `appendsTo` |
| `instructions`, `skills`, `task`, `model` | For agents |
| `program: { image, command }`, `checkpoint` | For programs. `checkpoint` is a file inside the unit that the next attempt starts with |
| `resources` | `cpus`, `memoryMiB`, `diskMiB` (scratch space at `/work`), `gpus`, `gpuKind`, `maxRunSeconds`, `maxWaitSeconds` (how long to wait for them before the node blocks) |
| `role` | Take unset fields from a Role |
| `inputs` | Each one of `from: <node>` (with `output: <name>` for a named output), `dataset: <ref>`, `import: <name>` or `model: <ref>` (a Model version's weights, for program nodes that train), with an optional `type` (JSON Schema) |
| `output` | The output contract: `strength`, plus `schema`, `invariants` or `checks` |
| `outputs` | Named outputs beside the final answer: `name`, `file` (for an agent with a sandbox Tool), `checks`, `labels` |
| `touches`, `graphRole` | `derivation`/`effect`; `work`/`check`/`declassify`/`fuse` |
| `appendsTo`, `registers`, `exportsTo`, `carriesOut` | What an effect node may do: append to a Dataset; register a Model's or Skill's next version; export an artifact to another project; carry out the action another node proposed |
| `declassifyTo` | For a declassify node: the labels its output carries once approved |
| `tools`, `proposes`, `approval` | Granted tools; tools it may only propose; `each` or `preApproved` (bounded by tools and count, and by `targets` where a listed tool names a `targetArg`; with no `targets`, by count alone). With no `approval`, acts are made at once, except one of a risk class reserved for a person, which waits for a person's approval |
| `width`, `attemptModels`, `fuse` | Fan-out and its fuse |
| `recovery`, `budget`, `context` | Recovery per class, `seeFailure`, `amend` (agents only); `costCapUsd`, `maxTokens`; the context token budget |
| `questions`, `resolver` | How its questions expire, and who is offered them first |
| `staleness` | `re-derive`, `continue` or `discard` |
| `grows` | `maxNodes`, `maxDepth`, `maxWidth` |
| `agora` | The Conversations it joins |
| `appendsTo`, `registers`, `exportsTo`, `carriesOut`, `declassifyTo` | Declared effects |

### Model

```yaml
apiVersion: drome/v0
kind: Model
metadata: { name: gpt-oss-20b-groq, version: 1 }
spec:
  endpoint: https://api.groq.com/openai/v1   # an OpenAI-compatible server, as drome's host reaches it
  model: openai/gpt-oss-20b                  # sent verbatim as the request's "model"
  credential: groq                           # a Secret; sent only to this endpoint
  outside: true                              # beyond the trust boundary: needs the owner's approval
  contextWindow: 131072                      # optional: read from the server when left out
  timeoutSeconds: 120                        # wait for the next byte; default 300
  concurrency: 1                             # optional: requests in flight at once; default no limit
  toolCalls: true                            # false: the server gets no tools
  price: { inputPerMTok: 0, outputPerMTok: 0 }
```

A node's `budget.maxTokens` is sent as `max_tokens`. OpenAI's newer models (gpt-5 and the
o-series) refuse it: give their Model `responseLimit: max_completion_tokens`. A Model on
`claude-code:` takes no `responseLimit`.

drome doesn't serve models. It calls servers you run or rent. The easiest way to add one is the
[drome-add-model](Skills#add-a-model) skill.

A Model needs a `price`, and either an `endpoint` (with its `model`) or `weights`:

- **`contextWindow`**: the tokens one request may hold. Leave it out and drome reads it from the
  server when the version is applied (`/models`, or Claude Code's run), or takes 8,192 when the
  server names none; a server it can't reach refuses the version, `window-not-read`. Declared, it
  must be no larger than the server's (`window-exceeds-served`). It's read once and kept with the
  version; `object` shows it as `window`, with its source.
- **`concurrency`**: the most requests drome has in flight to this model's server at once; the
  rest wait, first in, first out. Models naming the same `endpoint` and `model` share one limit,
  the smallest declared. Leave it out and there is no limit.

- **`weights`**: the digest of a weights artifact in drome's store, for a model trained or packed
  for training with [academia](Tools#academia). A program node reads it as an input,
  `{ model: <name>[@<version>] }`. A version made by registration has weights and no endpoint, so
  it can't answer requests until the owner declares a version that adds the `endpoint` serving it.
- **`cache`**: how the server keeps projects' caches apart (`namespace`, `prefix`, `credential`),
  as the owner declares it. drome uses the strongest one listed. Default `[prefix]`.

#### Claude through Claude Code

A Model whose `endpoint` is `claude-code:` reaches Claude through Claude Code on drome's host,
signed in with your subscription. [Installation](Installation#optional-claude-through-claude-code)
has the setup. The drome-add-model skill doesn't make this kind of Model yet, so apply it
yourself:

```yaml
apiVersion: drome/v0
kind: Model
metadata: { name: claude-haiku-cc, version: 1 }
spec:
  endpoint: "claude-code:"
  model: haiku                         # passed to claude --model: haiku, sonnet, opus or a full id
  claudeCode: { version: "2.1.316" }   # the Claude Code version drome runs; required
  outside: true                        # Anthropic serves it: needs the owner's approval
  contextWindow: 200000
  timeoutSeconds: 300
  price: { inputPerMTok: 0, outputPerMTok: 0 }   # 0 on a subscription
```

- **No `credential`.** The login is the copy in `<state>/claude-code/`, not a Secret. drome
  refuses a `claude-code:` Model that names a credential or no `claudeCode.version`.
- **The version is checked.** Before each request drome runs `claude --version`. On any other
  version the request isn't sent, and the attempt fails `policy`, naming both versions. To move
  to a new version, link it and apply the Model's next version.
- **Claude Code is lent nothing but the login.** Each request runs one `claude` with no
  built-in tools, no settings, slash commands or saved sessions, an empty working folder and
  home folder removed afterwards, and a fixed environment. It doesn't retry; the policy's retries
  are the only ones.
- **Everything Anthropic receives is recorded.** Claude Code sends its requests through drome,
  which forwards them to `api.anthropic.com` and records each request and response in the job's
  log as an `upstream` record, with `Authorization`, `x-api-key` and cookies shown as
  `<redacted>`. Any other connection is refused and recorded, except the login's refresh at
  `platform.claude.com`.
- **Tools are drome's.** A node's tools reach Claude through a stub MCP server
  (`drome claude-code-stub`) that runs nothing. Claude's tool calls come back to drome, which
  runs them as for any other model, so each is a recorded call.
- **History is a transcript.** Earlier turns, tool calls and their results are sent as one
  prompt, with an instruction never to repeat a call already made.
- **Spend** is priced on the tokens Anthropic counted, cache writes and reads counted as input.
  The cost Claude Code reports is recorded beside it as `claudeCostUsd`, and counts against no
  cap.
- **Errors** are classed by what Anthropic answered: 429, 529 and 5xx are `transient`; a prompt
  too long is `capability`; any other 4xx, or no request reaching Anthropic (for example, not
  signed in), is `policy`. A `claude` that exits or falls silent mid-answer is `transient`.

### Secret

A credential. Only the owner writes it, and its value is write-only: drome never returns it,
shows it to a model or records it. Don't put the value in a file. Use
`drome secret set <name> --stdin` (see [Skills](Skills#add-a-model)).

#### Storing a secret

`drome secret set` takes the value **only from standard input**, never as an argument. A value
typed on the command line would stay in the shell's history. Run it on drome's host, or over
ssh to it. Never paste the value into a model session's chat.

**Pasting it.** Run the command on its own. It waits on an empty line with no prompt:

```bash
drome secret set <name> --stdin
```

1. Paste the value and press Enter.
2. Press **Ctrl-D** at the start of the next line. That ends the input, and drome reads the
   value. In Windows PowerShell, press **Ctrl-Z** and then Enter instead.

drome keeps the value without the trailing line ending.

**Over ssh**, add `-t` so that the paste and Ctrl-D reach the command:

```powershell
ssh -t ubuntu@homelab "drome secret set <name> --stdin"
```

**Without seeing it on screen**, in bash, read it into a variable first:

```bash
read -rs -p "value: " V; echo
printf '%s' "$V" | drome secret set <name> --stdin; unset V
```

**From an environment variable:** `$env:GROQ_API_KEY | drome secret set groq --stdin` in
PowerShell, or `printenv GROQ_API_KEY | drome secret set groq --stdin` in bash.

**What you see.** drome answers `{"name":"<name>","project":"default","version":1}`, and never
the value. Setting the name again stores the next version, and drome uses the newest one. To
check that a Secret is there, run `drome objects --kind Secret`.

**If the value was typed as an argument**, the command fails, but the value is now in the
shell's history. In bash, run `history -c; history -w` to clear it, then set the secret as
above. If the value also reached a chat, a screenshot or a log, get a new one from wherever it
came from (the API's console, or the tool's app) and set that as the next version.

### Policy

What any job under it may do. Policies are layered, and each layer can only tighten the one
above it:

1. the base policy
2. the owner's policy: the Policy named `owner` in the project `shared`. Apply a new version and it
   is in force, with no restart
3. the project's policy, which its Project names
4. the job's own policy: the one it names, else the Policy `default`, else the base policy
5. the job itself

`placement` holds in every layer at once: content at a level reaches a model or a tool only if
each of the owner's, the project's and the job's policy that lists that level lists it. A job that
names a looser Policy is still held to the owner's and its project's placement, and a refusal
names the policy that did not place it, as `owner@2`.

```yaml
apiVersion: drome/v0
kind: Policy
metadata: { name: trust-boundary, version: 1 }
spec:
  notify: inbox                    # where questions are announced
  approvers: [ubuntu]              # who answers them
  questions: { deadlineSeconds: 600, onExpiry: fail }
  placement:                       # which models may see content at each level
    - confidentiality: private
      models: [qwen35-4b-homelab]
```

| Policy field | |
|---|---|
| `notify` | The channel announcing a question to a person; `inbox` is drome's own. Required |
| `approvers` | Who answers its approval questions. With none, an act waiting for approval is denied at once |
| `readers` | For each principal, the people who may read a question private to it |
| `questions` | Default `deadlineSeconds`, `onExpiry` (`fail`, `default` with its `default` answer, or `cancelSubgraph`) and `agentSeconds` (how long the scheduling agent has first; default 600) |
| `reservedForPerson` | Further risk classes only a person may approve. `delete`, `spend` and `send-outside` always are |
| `placement` | Which models and tools may receive content of each confidentiality |
| `useRestrictions` | The use restrictions unlabelled data receives |
| `adoption` | For a Model or Skill: the `cases` a new version runs on beside the current one, and the `margin` it must win by before the owner is asked |
| `isolation` | The weakest isolation an attempt may run under |
| `maxResources`, `maxWidth` | The most any node may declare |
| `resourceWaitSeconds` | How long an attempt waits for resources before its node blocks, when the node sets no `maxWaitSeconds` |
| `recovery` | The most any node may declare: `maxTransientRetries`, `maxEscalations`, `escalationModels` |
| `context` | `defaultBudget` for nodes saying `auto`; `warnFraction` for the budget warning; `spill` (`limitBytes`, `headBytes`, `tailBytes`) for long tool results |
| `agora` | `waitSeconds`: the longest one wait in a conversation lasts; default 60 |
| `candidateRetentionSeconds` | How long a candidate a fuse didn't emit stays readable; default five days |
| `leaseSeconds` | How soon drome notices a stopped unit; default 30 |
| `blockLimit` | How often a node may block before its question goes to a person |
| `loopThreshold` | How many identical calls in a row before the next is stopped |
| `mode` | How a change reaches running jobs: `follow` (attempts started after it) or `pinned` (the version admitted with) |
| `baseRules` | The base policy's rules, stated so they can be seen kept: `unlabelledArtifacts` (`strictest`), `reservedClasses`, `egress` (`task-only`). A looser value is refused |
| `description` | Free text for people; never shown to a model |

### Check

```yaml
apiVersion: drome/v0
kind: Check
metadata: { name: nonempty, version: 1 }
spec:
  runs:
    image: docker.io/library/busybox:1.37        # must be in containerd's namespace "drome"
    command: ["sh", "-c", "test -s /run/drome/output"]
  falsePositiveRate: 1          # measured elsewhere: both or neither
  validatedCandidates: 1
```

Exit codes: 0 pass, 1 fail, 2 undecided. What the Check prints is kept as evidence.
`resources` gives it CPUs, memory or a GPU. `flagged: true` on a new version stops every job
that names any version of the Check.

A Check may instead name a **call of a Tool**, `call` in place of `runs` (one or the other,
never both):

```yaml
apiVersion: drome/v0
kind: Check
metadata: { name: judged-by-tool, version: 1 }
spec:
  call:
    tool: judge.verdict          # <tool>.<call>; the job's project must be granted it
    output: answer               # the argument that takes the judged output, as an artifact
    cases: cases                 # with the Check's `cases`: the argument that takes them
    arguments: { strict: true }  # given as written; may not hold `output` or `cases`
    maxRunSeconds: 900           # default 600; a call still working then is cancelled: error
  cases: my-cases
```

drome makes the call itself, with no unit of the job's, and logs it in the project's calls as
the Check's (`drome calls --made`). The call answers `{"result", "why"}` with no cases,
`{"results": [...]}` with cases, or `{"answers": [...]}` when a `judge` follows; anything else
is the Check's `error`, and a failed call is never retried. The judge may be a model, a person,
or a **program**, `judge: {program: {image, command}}`, which reads `/run/drome/answers.jsonl`
and the cases in a unit of its own and writes `results.jsonl`; a Check with `call` and
`resources` must have one, as the resources are its. A Tool whose call judges follows TOOLS.md's
rule T-17.

### Tool

A tool server drome may call, served over Streamable HTTP or started by drome, or a sandbox tool
drome runs itself. A server Tool is the **server**, and lists the **calls** of it that drome may
make; each call has its own class and what goes with it.

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: mail, version: 1 }
spec:
  endpoint: mcp://10.0.0.5:8080/mcp
  credential: mail
  source: { confidentiality: { level: internal }, integrity: untrusted }
  calls:
    search: { class: reads }
    send:
      class: acts                  # reads | acts; acts when left out
      riskClass: send-outside      # required for acts
      compensation: { reason: An email cannot be unsent. }
      idempotencyKey: supported
      targetArg: to
```

- **What goes where.** The server's part (`endpoint` or `server`, `credential`, `outside`,
  `source`, `timeoutSeconds`, `maxRunSeconds`, a started Tool's `resources`) is the Tool's. A
  call's `class`, `riskClass`, `idempotencyKey`, `targetArg`, `compensation`, `description` and
  `parameters` are under its name in `calls`, and refused beside them. drome's own Tools, the
  ssh Tool and the sandbox Tools below, list no calls.
- **Naming a call.** A node grants `mail.send`, or `mail` for every call the Tool lists; the
  same goes for `proposes`, `approval.tools`, a member's `tools` and a compensation's `tool`. A
  model is offered `mail_send` (at most 64 characters), and a program calls `drome-call
  mail.send`, or `drome-call mail` where the Tool lists one call.
- **A Tool of an earlier drome** with no `calls` is refused now. One already in drome's database
  is read as listing one call named as the Tool, and a job admitted with it keeps running; apply
  it again in the calls form.

`class` is drome's policy, not the server's claim. `reads` has no effect, `sandbox` acts only
inside the attempt's throwaway sandbox, and `acts` changes the world: it is recorded before it
is made, and waits for approval as its node's `approval` says. An act of a risk class reserved
for a person (`delete`, `spend`, `send-outside` and the policy's `reservedForPerson`) waits for
a person's approval even under a node that declares none.

**What a model is offered.** A call's `description` (what it does and when to use it) and
`parameters` (a JSON Schema of an object) are offered to the model with it. A call that declares
neither takes its server's own, read once from `tools/list` when the version is applied, for the
whole Tool; `drome object Tool <name>` shows each call's `definition` and whether it was
`declared` or `served`; a
server that can't be read refuses the version, `definition-not-read`, and parameters that aren't an
object's schema are refused `parameters-not-a-schema`.

#### A Tool drome starts

A Tool can name a program in place of an endpoint. drome then starts that server in a unit of
its own for each call, speaks MCP to it on its standard input and output, and removes the unit
when the call ends.

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: train, version: 1 }
spec:
  server:
    image: academia:0.9.1
    command: [academia, serve]
    stateMiB: 8192                 # optional: a folder /state the server may write
    stateKey: [model, examples]    # optional: the arguments that decide which /state a call gets
  resources: { gpus: 1, gpuKind: arc, cpus: 4, memoryMiB: 16384, diskMiB: 30000, maxWaitSeconds: 600 }
  maxRunSeconds: 14400
  calls:
    train: { class: reads }
```

- **`resources`** are the Tool's own, apart from the node's: the unit of a call gets them. They
  need a `maxWaitSeconds`, or a policy with `resourceWaitSeconds`. A node that needs less for its
  call declares `toolResources` by the Tool's name.
- **`/state`** outlives the call. Two calls of the same call with the same key get the same folder, so a second
  attempt can go on from the first one's checkpoint. Without `stateKey` the key is the call's
  whole content; with it, only the arguments named. The call's settlement records `stateBytes`,
  what `/state` held when the call ended.
- The server reads what it was given in `/run/tool/resources.json`.
- A GPU's image is proven on the host before its first use, as for a program node (see
  [The GPU probe](Tools#the-gpu-probe)).

#### What drome and a tool server agree on

The rules a tool server must keep are in the repository as `specs/TOOLS.md`, rules T-1 to T-17,
and `drome tool spec` prints the copy your build was made with. In short:

- **The MCP revision.** drome speaks revision 2026-07-28, each request standing alone, and falls
  back once to 2025-06-18 for a server that only knows that. A server that takes neither fails
  the attempt, `tool-revision-unsupported`.
- **`Mcp-Name` matches the body.** Over HTTP at 2026-07-28, drome sends the header `Mcp-Name`
  with the body's `name` (`tools/call`), `uri` (`resources/read`) or `taskId` (`tasks/get`,
  `tasks/cancel`). A server may refuse a request where the two differ. For the call
  `<tool>.<call>` it is the call's name. A value that isn't printable ASCII, has a space at
  either end, or already looks like `=?base64?<text>?=` is sent in base64 in that form.
- **Long calls are tasks.** A server may answer a call with a task. drome asks about it until it
  ends, records each status, cancels it when the attempt ends, and takes it up again after a
  restart.
- **Artifacts go beside the call, not inside it.** An argument or a result names an artifact as
  `{"artifact": "sha256:<hex>", "bytes": <n>}`. For a Tool at an endpoint, drome sends the bytes
  with `PUT <endpoint>/artifacts/<hex>` before the call, unless the server already holds them,
  and fetches what the tool made with `GET`. For a Tool drome starts, they are files:
  `/artifacts/<hex>` to read, `/out/<hex>` to write.
- **A tool says why it failed.** An error result may carry `drome/class` in its `_meta`, and the
  attempt then fails with that class.

- **A tool may bring its manifest and its skill** (T-15, T-16). It serves the MCP resource
  `drome://tool.yaml`, a Tool's `calls` and nothing of the server's part, and its Agent Skills
  under `skill://<name>/`. `drome install` reads both.

Check a server against the rules with `drome tool check` (see [the CLI](MCP-and-CLI#the-cli)); it
judges T-15 and T-16 where the server serves them, and skips them where it doesn't.

#### Installing a tool

The owner installs a tool server that brings its template in one call, while drome serves:

```bash
drome install mcp://10.0.0.7:8770/mcp --credential panorama-token --outside
drome install --image academia:0.9.1 --name train --spec train-server.yaml -- academia serve
```

drome reads `drome://tool.yaml` and the skills, then `tools/list`, builds a `Tool` from the
template's `calls` and your arguments (`--name`, `--project`, `--credential`, `--outside`,
`--keep`, `--state-mib <n>`, and `--spec <file>` for the rest of the server's part), and applies it
as the next version of that name. Every refusal of an apply is a refusal of the install, and
nothing is recorded until the apply succeeds. Installing grants nothing: a member reaches its
calls once the Project lists them. An outside Tool still needs the owner's approval before use.

- **What was installed** is kept with the version, `installed`: each call's definition and each
  skill file's SHA-256. Remove it with `drome delete Tool <name>`, as any Tool.
- **A tool that changed under drome.** An installed Tool at an endpoint is compared with its
  server at most once a minute, a started one at each call. A definition that no longer matches
  marks the version `changed`, and a call of it fails `tool-changed` until you install it again.

#### A server drome keeps

A started Tool with `server: { keep: true }` is not started for each call: drome starts its
server when it is applied, and again when drome starts, keeps one server for each version in use,
and sends every call to it, several at once. It is started again within 10 s of an end, and left
`down` after five ends in 10 minutes; `drome object Tool <name>` shows `kept: {state, since,
starts}`. Its `resources` are held while it runs, so `drome hosts` counts them. With `stateMiB` it
has one `/state` that every start and version shares, removed only with the Tool. `keep` and
`stateKey` don't go together.

- **Known gaps, at this build:** a kept Tool's `/state` is a folder of drome's host, not bounded
  by `stateMiB`, and writable by every user (mode 0777), since drome does not run as root.

#### A session calls a tool: `calls` and `call`

A session reaches the calls of its project's Tools through drome, as a node does, with no job:

```bash
drome calls --project pa                      # the calls you may make, with class and parameters
drome call mail.search query.json --project pa
drome calls --made --project pa               # the direct calls made, by whom, when, and how they ended
```

The gate is who may call: your entry in the Project lists the call, an outside Tool is approved,
and the Tool is not `changed`. A call that acts is not held for approval; it is recorded, with its
caller, in the project's record of direct calls, which keeps no argument and no result. A long call
is answered as a task to an MCP client that keeps tasks; any other gets its `id` and reads it with
`drome call --id <id>`, or cancels it with `--cancel`. An artifact the tool made is kept as the
project's, and read with `drome artifact`.

An installed tool's skills are listed by `skills` beside drome's own, to the members of its
project and the owner, each entry naming its `tool`, and are read with `drome skill get` or as
resources.

#### A program calls a Tool: `drome-call`

Every program unit has `drome-call` beside `drome-input` and `drome-output`. It makes one call of
a Tool the node is granted:

```bash
drome-call [--json] [--input <argument>=<input>]... [--output <field>[=<output>]] <tool> [<file>]
```

- `<file>` holds the arguments as one JSON object; with no file, the arguments are empty.
- `--input model=base` sets the argument `model` to the artifact of the node's input `base`. An
  input that reads a Dataset becomes the list of its items. Given twice for one argument, it
  makes a list.
- `--output weights` publishes the artifact the result names at `weights` as the node's output,
  or as the output you name after `=`.
- It writes the result's text to standard output, or its structured content with `--json`.
- Exit status: 0 on success; 1 when the tool answered an error, the Tool is not granted, or the
  result names no artifact at the field; 2 for a usage error; 3 when it cannot reach drome. When
  the tool gave a failure class, `drome-call` ends the attempt with that class.

#### A sandbox Tool

`class: sandbox` with `sandbox: { image, command }` runs the command in the attempt's own unit for
each call, with no network; the unit is thrown away with the attempt. Its working directory is
`/tmp`. drome adds a paragraph to its description telling the model that code there reads the
node's inputs with `drome-input list` and `drome-input read <name>`, and hands over a named output by
writing the output's `file` and calling `drome_publish`.

#### The ssh Tool

A Tool whose `endpoint` is `drome:ssh` runs one command on a host it lists, logged in as that host's
user with the private key its `credential` (a Secret) holds:

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: router-ssh, version: 1 }
spec:
  endpoint: drome:ssh
  class: acts                    # reads or acts; acts when left out
  riskClass: configure-device
  compensation: { command: /sbin/reload_config, reason: Reloads the saved configuration. }
  credential: router-key
  ssh:
    hosts:
      - { name: router, address: 192.168.1.1, user: root, hostKey: "ssh-ed25519 AAAA..." }
```

- A call gives `host`, `command` and optional `stdin`, and is answered the exit status, standard
  output and standard error, each cut at 1 MiB, saying so.
- A host the Tool doesn't list is refused `host-not-listed` before any connection; one presenting
  another key than `hostKey` is refused `host-key-mismatch`. The key reaches the host as a login and
  nowhere else; a missing or rejected key gives `login-refused`.
- A command still running after the Tool's `timeoutSeconds` is ended, `timed out`.
- The call's `host` is its target, so pre-approval by target names hosts. An `acts` ssh Tool's
  compensation is a `command`, run once on the act's host if a person accepts it, or `none` with a
  reason.

#### The VM sandbox

A sandbox Tool declaring `vm` boots a fresh VM, with QEMU in the attempt's own unit, from a disk
image held as a Dataset item; the VM is gone when the attempt ends, and the item is never changed.

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: test-router, version: 1 }
spec:
  class: sandbox
  description: OpenWrt 25.12.6, for testing configuration changes.
  vm:
    disk: 27d6a991...0162        # the image item's digest
    ports: [22, 80]              # forwarded to 127.0.0.1 in the unit; default [22]
    address: 192.168.1.1         # the image's own fixed address, if it has one; else DHCP
    kvm: true                    # only where the host lists kvm
    user: root                   # default root; key: <a test key item's digest>, optional
    memoryMiB: 512
    cpus: 1
  source: { confidentiality: { level: public }, use: [], integrity: trusted }
```

- A model calls `boot` first, which answers the local port of each forwarded port; then `vm` runs a
  command in the VM over ssh, `run` runs one in the unit beside it, and `put` copies one of the
  node's inputs into the VM. Code beside the VM reaches it on the forwarded ports; the VM reaches
  nothing outside the unit.
- The image is imported with `drome dataset import` and named by its item's digest; a digest no
  Dataset holds is refused `unknown-item`. The attempt's lineage names it.
- `kvm: true` is admitted only where a host lists `kvm` ([Declaring KVM](Installation#declaring-kvm)),
  else refused `no-kvm`. A boot given KVM that can't use it fails `kvm-unusable`: declare
  `kvm: false` to boot emulated, several times slower.
- The image drome runs is `drome-vm:<drome's version>`, built with `python3 code/vm/build.py` on
  drome's host.

### Dataset

A source of artifacts with declared labels, and a series that jobs append to. Each append is a
new version, and items are never rewritten.

```yaml
apiVersion: drome/v0
kind: Dataset
metadata: { name: customer-c0001, version: 1 }
spec:
  labels:
    confidentiality: { level: private, principal: c-0001 }
    use: []
    integrity: trusted
```

A job reads, and appends to, the Dataset of that name in its own project, else in `shared`. Two
projects may each have a Dataset of one name: they are two Datasets, and a job never reaches
another project's.

#### Adding items to a Dataset

Items are never changed: a Dataset only gains items, and each item has a number, a digest and,
when it came from a file, a path.

- **From your session:** ask it to add the item. It uses the MCP tool
  [`dataset_import`](MCP-and-CLI#dataset_import), for a text of at most 1 MiB.
- **A folder or files:** `drome dataset import` streams each file as one item, holding one file
  open at a time, so it suits large files such as a packed model and folders of thousands:

  ```bash
  drome dataset import <name> notes/                 # every file under the folder, at any depth
  drome dataset import <name> item1.json item2.json  # named files
  ```

  - **One import is one version**, holding every item it added; the answer names the version and
    each item's number, path and digest.
  - **Paths** are relative to the directory the command runs in; a file outside it is refused. Run
    it where the paths will mean something to a model reading them.
  - **A folder** skips hidden paths, symbolic links and binary files (a zero byte in the first 8 KiB),
    listing each with its reason.
  - **A file already there unchanged** is skipped and counted `present`; an import that adds
    nothing makes no version.
  - **A changed file** is a correction: a new item superseding the latest item at its path, shown as
    `corrects <n>`. A node reading the Dataset is still given every item, the superseded ones too,
    each with its path and what it supersedes.
  - **All or nothing**: if a file can't be read, or drome refuses, nothing is added (exit 2 naming
    the file, or 1 with the refusal).

The raw API, `POST /v0/datasets/<name>/items` on drome's socket, does the same. On drome's host:

```bash
curl -s --unix-socket /run/drome/api.sock -X POST --data-binary @item.json \
  http://drome/v0/datasets/<name>/items
```

From a Windows PC, in PowerShell, piped over SSH:

```powershell
Get-Content -Raw item.json | ssh <drome-host> "curl -s --unix-socket /run/drome/api.sock -X POST --data-binary @- http://drome/v0/datasets/<name>/items"
```

With curl, use `-T <file>` for a large file instead of `--data-binary`: it streams the file
rather than holding it in memory. From Python, `client.import_artifact(dataset, data)` does the
same.

#### Deleting a Dataset

Only the owner deletes a Dataset, with `drome delete Dataset <name>`, the MCP tool
[`delete`](MCP-and-CLI#delete), or `DELETE /v0/objects/Dataset/<name>`. (Before batch fixes-16
a Dataset had a command and a tool of its own, `drome dataset delete` and `dataset_delete`;
they are gone.) It can't be undone:

- The name is free at once: a Dataset applied under it again is a new one, with no items.
- Each item's content is erased from the store, unless another Dataset's item or a published
  artifact holds the same bytes. The answer counts the items, those erased and those kept.
- Past jobs' lineage still names the items, marked deleted.
- A Dataset that an unfinished job reads or appends to, or that a Schedule not ended names, is
  refused `in-use`, naming each.

### Schedule

Each firing admits a new job, named `<schedule>-<n>`.

```yaml
apiVersion: drome/v0
kind: Schedule
metadata: { name: weekly-prices, version: 1 }
spec:
  trigger: { cron: "0 6 * * 1", timeZone: Europe/Madrid, manual: true }
  overlap: skip                # skip | queue | replace, when the previous run is still going
  missed: { runLatest: true, withinSeconds: 86400 }
  budget: { perPeriodUsd: 1.00, periodSeconds: 604800 }
  job: { ... }                 # a job spec, or { template: ..., params: ... }
```

A `cron` trigger needs a `timeZone`. Every firing is recorded, including skipped ones and the
reason they were skipped.

### Conversation

A shared channel for agent nodes that name it under `agora`. You and your session can join too.
Every message carries the conversation's labels, which never change. See
[agora](Tools#agora) for how it works.

```yaml
apiVersion: drome/v0
kind: Conversation
metadata: { name: examples-chat, version: 1 }
spec:
  description: Models choosing a name together.
  labels:
    confidentiality: { level: public }
    use: [outside-provenance]
    integrity: trusted
```

A Conversation's messages are held by an **agora**. With the fields above alone, that is the
agora drome starts for itself. Three more fields name another one:

| Field | |
|---|---|
| `endpoint` | The agora that holds it, as `mcp://host:port/mcp`. Fixed across versions, as the labels are |
| `credential` | The Secret holding drome's token as a participant of that agora |
| `outside` | `true` when that agora is not in your custody: what its messages reach is marked `outside-provenance`, and nothing joins it until you approve the Conversation for the project. Needs an `endpoint` |

See [A conversation shared with others](Tools#a-conversation-shared-with-others).

### Project

```yaml
apiVersion: drome/v0
kind: Project
metadata: { name: legal, version: 1 }
spec:
  members:
    - principal: alice
      kinds: [Job, Dataset, Schedule]
      tools: [shared/search]
  policy: legal-policy
  budget: { perPeriodUsd: 20, periodSeconds: 2592000 }
  acceptsExportsFrom: [research]
```

`storage: { detailLogsHost: <host> }` sets the host that keeps the project's execution detail.
Only the owner declares Projects.

### Role and Template

- **Role.** The reusable part of an agent node: `instructions`, `skills`, `model`, `tools`,
  `output`, `recovery`, `budget` and more. A node names it with `role:` and takes each field it
  doesn't set itself. Lists are replaced, not merged.
- **Template.** A job with `${param}` placeholders, for one class of task. A job or a
  Schedule's job names it with `template:` and `params:`.

```yaml
apiVersion: drome/v0
kind: Template
metadata: { name: hello, version: 1 }
spec:
  params:
    model: { type: ref }
  job:
    nodes:
      - name: hello
        executes: agent
        model: ${model}
        task: Introduce yourself.
    budget: { costCapUsd: 0.01, deadlineSeconds: 600 }
```

### Skill

Text an agent node loads for its task. Declare it once and name it from any node. This is
drome's own kind, used inside jobs. It is not the same as the Agent Skills drome serves to your
harness, which are covered on [Skills](Skills).

```yaml
apiVersion: drome/v0
kind: Skill
metadata: { name: python-style, version: 1 }
spec:
  text: |
    Write Python 3.10 or later. Use only the standard library unless the task names a package.
    Raise ValueError for bad input; never return None to signal an error.
```

```yaml
nodes:
  - name: code
    executes: agent
    model: qwen3-coder-30b-openrouter
    skills: [python-style]
    task: Write parse_duration(text) ...
```

How drome uses it:

- **Its place in the request.** A node's skills come after its instructions and before its
  task, in every request the node makes.
- **Never pruned.** When drome trims a long context to fit the budget, skills stay, like
  instructions and the task.
- **Pinned at admission.** `python-style` resolves to its latest version when the job is
  admitted. Pin a version with `python-style@1`. Name a skill in the shared project with
  `shared/python-style`.
- **In Roles.** A [Role](#role-and-template) can carry `skills`, so every node that names the
  Role loads them.

**Skills a job improves.** An effect node can register a new version of a Skill, or of a Model,
from an artifact it read:

```yaml
- name: publish-skill
  executes: agent
  touches: effect
  registers: { kind: Skill, name: python-style }
  inputs: [{ from: improve }]
```

A registration has to earn its place:

- it must beat the current version on the owner's adoption cases
- the owner sees the comparison and must allow it
- it is a new version, never a change to the old one
- it records the job, the artifact's digest and its receipt
- it carries the labels of the artifact it came from, so a skill learned from private data
  stays private
