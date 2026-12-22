# Troubleshooting

drome tells you why. Every refusal names a code and lists **every** reason, and every failed
attempt records its class and its evidence. Start by reading what drome said:

| To see | Use |
|---|---|
| Why a manifest was refused | `apply`'s answer: `refused`, with `reasons` |
| Where a job stands | `view` with `show: status`: nodes by state, spend, open questions |
| What happened, step by step | `view` with `show: log`, or `drome view <job> --follow` |
| What a model or tool was sent, and what it answered | `detail <job> <call>` |
| What a result rests on, and what wasn't checked | `artifact <digest> --receipt` |
| What is waiting for you | `requests` |

## Connecting

**`the socket /run/drome/api.sock is not reached` (CLI exit status 3)**

- Is drome running? Check `systemctl status drome`.
- Are you in the group `drome`? Check with `id`, and log in again after `usermod`.
- Was drome started with `--socket`? Then pass the same `--socket` to the CLI.

**The harness shows no drome tools, or the MCP server won't start**

- Run the harness's command by hand:
  `ssh -o BatchMode=yes drome-host drome/bin/drome build`. It must succeed without a prompt.
- On Windows, give the full path to `C:\Windows\System32\OpenSSH\ssh.exe`, so the MCP server
  uses the Windows ssh agent where your key is.

**A tool or argument from this guide is missing in your session**

A session keeps the tool list from when it started, and its MCP server is still the old
binary's `drome mcp` process: it reaches the new drome but offers only the old tools (such as no
`hosts`). After upgrading drome, reconnect the MCP server or start a new session; in the Claude desktop
app, quit the app and open it again, since a new chat reuses the old connection. `build` lists
the areas the running drome has built.

## Admission refusals

| Refusal says | What to do |
|---|---|
| An unknown field | Check the spelling against [Manifests](Concepts-and-Manifests#manifests). drome never ignores a field it doesn't know. Remove any `status` |
| `budget` or a model missing | No default exists for these. Declare `budget: { costCapUsd, deadlineSeconds }` and each agent node's `model` |
| A reference not found | Apply the Model, Check or Policy first. Check the name, the project (`shared/<name>`) and any pinned `@version` |
| An outside Model or Tool not approved | The owner approves it for the project: `approve` with `kind: Model` |
| Placement: a node, a model and `private` | The job would send private content to a model the policy doesn't allow. Move that node to an allowed model, or don't give it the private input |
| Tool calls, on a model with `toolCalls: false` | That node needs a tool call (a tool, `agora`, appends, exports, growth). Use another model |
| A Check not validated | Acceptance contracts and fuses need a Check that declares `falsePositiveRate` and `validatedCandidates` |
| A Check `flagged` | Its newest version is flagged as passing wrong work. Use another Check, or a new unflagged version |
| `cancelled` on a Schedule | A cancelled Schedule's name stays taken until the owner deletes it: `drome delete Schedule <name>`. Then apply it again, or apply it under a new name |
| `gpu-probe-failed` | Every GPU of that kind failed the image's probe. See [The GPU probe](Tools#the-gpu-probe) |
| `gpu-backend-mismatch` | The node's image is for another GPU backend (`xpu` against `cuda`). Name the image for the GPU's backend, such as `academia:<version>-cuda` for NVIDIA |
| Width above 1 | A fanned-out node must be a derivation, read only by exactly one fuse, and within the policy's `maxWidth` |
| `window-not-read` | A Model declaring no `contextWindow` whose server couldn't be read when it was applied. Start the server, or declare the window |
| `window-exceeds-served` | The declared `contextWindow` is larger than the server's. Declare the server's, or leave it out |
| `definition-not-read` | An MCP Tool declaring no `description` or `parameters` whose server couldn't be read. Start the server, or declare both |
| `parameters-not-a-schema` | A Tool's `parameters` must be a JSON Schema whose `type` is `object` |
| `output-declaration` | Named outputs: a name repeated or `answer`, a `file` on a node with no sandbox Tool, or none on one that has |
| `amend-on-program` | `recovery.amend` is for agent nodes only. A program keeps what it needs in its `checkpoint` |
| `unknown-item` | A VM sandbox's `disk` or `key` names a digest no Dataset holds. Import the image first |
| `no-kvm` | A VM sandbox declares `kvm: true` and no host lists `kvm`. Declare `kvm: false`, or [declare KVM](Installation#declaring-kvm) |

## Adding a model

`endpoint_models` and the [drome-add-model](Skills#add-a-model) skill can return these:

| Code | Meaning |
|---|---|
| `endpoint-unreachable` | No connection from **drome's host**, a TLS failure, or no answer in time. `127.0.0.1` means drome's host, not your laptop |
| `endpoint-status` | The server answered with an HTTP error. 401 or 403 usually means a missing or wrong key |
| `endpoint-not-a-list` | The server answered, but not with an OpenAI-style model list. The URL probably lacks `/v1` |
| `no-credential` | The project has no Secret by that name. Run `drome secret set <name> --stdin` |
| `not-the-owner` | Only the owner may ask an endpoint. Run as the user given to `--owner` |

## Tools at run time

| Error | What to do |
|---|---|
| `host-not-listed` | The ssh call named a host the Tool doesn't list |
| `host-key-mismatch` | The host presented another key than its `hostKey`. Check the host before changing the pin |
| `login-refused` | The Tool names no `credential`, or the host doesn't accept its key |
| `output-not-declared` | `drome_publish` named an output the node doesn't declare |
| `output-file-missing` | `drome_publish` found no file at the output's `file` in the sandbox |
| `output-missing` | The attempt ended without handing over every declared output, so nothing was published |
| `kvm-unusable` | The VM sandbox was given `/dev/kvm` but couldn't use it. Declare `kvm: false` in the Tool to boot it emulated |

## Tool servers

| What you see | Why, and what to do |
|---|---|
| A job is refused `no-resource-wait`, naming a node's Tool | The Tool declares `resources` and no wait for them. Add `maxWaitSeconds` to the Tool's `resources`, or `resourceWaitSeconds` to the policy |
| A node's attempt fails `sh: cannot create args.json: Read-only file system` | A program unit's working directory is read-only. Write the arguments under `/tmp`: `cd /tmp && ...` |
| `drome tool check` answers `is not an mcp:// endpoint` | Give the address as `mcp://host:port/mcp`, not `http://` |
| `drome tool check --image` says there is no such image in containerd's namespace | Import the image into the namespace the message names, or name the one that holds it with `--namespace` (in builds with batch fixes-19, 2026-11-30, or later) |
| A server refuses drome's requests with `-32020`, or `drome tool check` fails T-15 and T-16 for a server that keeps them | The server checks the header `Mcp-Name`, and a drome built before batch fixes-19 (2026-11-30) left it out of some requests and sent the wrong name in others. Use a newer build |
| `academia train` (or `pretrain`, `corpus`) exits 2 and names `academia serve` | From academia 0.8.0 these are tools, not commands. See [academia's tools](Tools#the-tools-of-academia-serve) |
| `drome install --image academia:0.10.0@sha256:…` is refused `template-not-read`, saying there is no such image | drome finds an image by its name alone. Name it `academia:0.10.0`. Its digest was checked when the image was taken from the pin |
| Taking academia from the pin stops with `CERTIFICATE_VERIFY_FAILED` | The host does not trust your Gitea's certificate. Set `SSL_CERT_FILE` to that certificate, after checking its fingerprint |
| Installing academia is refused `skill-name-taken` for `drome-train-model` | The drome predates academia 0.10.0 and still serves that skill itself. Use a drome built after batch academia-pin (2026-12-03) |
| Training at an endpoint is slow, and the run's first status is `starting on cpu` | The image's backend found no GPU on that host, or the server was started with `--device cpu`. Use the image that matches the GPU (`-cuda` for NVIDIA). academia 0.8.0 trained on the CPU unless given `--device` |
| An attempt fails `tool-revision-unsupported` | The server speaks neither MCP revision drome does (2026-07-28, 2025-06-18) |
| An attempt fails `transient` with `tool-resources-busy` | A Tool drome starts waited for its GPU or memory past its `maxWaitSeconds`. Free the resource, or raise the wait |
| An attempt fails `transient` with `artifact-not-delivered` or `artifact-not-fetched` | drome could not send an input to the tool's endpoint, or fetch what it made, or the bytes did not match the digest named. Check the server's `/artifacts` routes with `drome tool check ... --artifact <argument>` |
| `drome-call` exits 1 naming a field | The tool's result names no artifact at the field given to `--output`. `train` and `pretrain` answer at `weights`, `corpus` at `item` |

## Conversations and the agora

| What you see | Why, and what to do |
|---|---|
| `drome serve` won't start: `no agora binary beside drome` | The `agora` binary is not in the same folder as `drome`. Build it (`cargo build -p agora --release`) and copy it there |
| A Conversation is refused `agora-not-reached` | drome could not reach the `endpoint`, or the agora refused the token. Check the address ends in `/mcp`, that the agora serves, and that `credential` names the Secret with the token `agora participant add` printed |
| A Conversation is refused `conversation-agora-fixed` | A later version names another `endpoint` or `credential`. They are fixed; declare a new Conversation |
| A Conversation with `outside: true` is refused as not matching the schema | `outside` needs an `endpoint`: drome's own agora is never outside |
| A job is rejected naming an outside Conversation | You haven't approved it for the project: `drome approve Conversation <name>` |
| A member's attempt fails `transient` with `agora-not-reached` | The agora did not answer at a post, a push or a wait. The node's retry meets it again |
| A member's attempt fails `policy` with `agora-asked-input` | The agora's task asked for input. drome gives an agora no more than a tool: it cancels the task |
| Reading messages answers 502 `agora-not-reached` | The Conversation's agora is down. drome's own copies are still in its store |
| A member's post is refused `message-too-long` | The text is longer than the agora's conversation takes (`maxBytes`), or than the policy's spill limit on drome's own agora |
| A request to an agora is answered 401 | No token, or one that agora did not make. Each agora has its own participants |

## A job that doesn't finish

**A node is `blocked`.** It is waiting on a question, not failing. Look at `requests` and
respond with `response`. For an approval, respond `allow` to allow; anything else denies. An
unanswered question takes its `onExpiry` action at its deadline.

**A response is refused.** `bad-response`: the request has `expects`, and the response isn't
JSON that meets it. `response-too-long`: shorten it. `not-offered`: the request is offered to
someone else, for example a session responding after the request passed to the owner.
`reserved-for-person`: only a person may answer this question, so respond as the owner.

**The job was `abandoned`.** It ran out of budget or deadline, or an acceptance question went
unanswered. It delivers what its result node has. Raise `costCapUsd` or `deadlineSeconds`, or
answer sooner.

**An attempt is `waiting`.** A program node is waiting for the CPUs, memory or GPU it declared.
After `maxWaitSeconds`, the node blocks.

**The job is `failed`.** Its result can no longer be produced. A `policy` failure is never
retried; see below.

## Model failures

| Symptom | Class | What to do |
|---|---|---|
| Response cut short: `finish_reason` `length` | `capability` | Raise the node's `budget.maxTokens`. Reasoning models spend many tokens thinking before they answer |
| Output failed its checks | `capability` | drome moves to the next model in `recovery.capability.pool`. Add stronger models to the pool, and set `seeFailure: true` |
| `Unsupported parameter: 'max_tokens'` ... `Use 'max_completion_tokens' instead` | `policy` | The server is one of OpenAI's newer models. Apply the Model again, a version up, with `responseLimit: max_completion_tokens` |
| Timed out on slow hardware | `transient` | Raise the Model's `timeoutSeconds` (300 for a slow server). It is the wait for the *next byte*, so a stream that keeps sending is never cut |
| 4xx from the server, other than 429 | `policy` | The Model is probably declared wrong (its `model` id, or its key). Fix it and apply the next version |
| 5xx, 429 or a dropped connection | `transient` | Retried with backoff. Check the server if it keeps happening |
| The server's chat template refuses the request | — | drome sends the roles in strict alternation. If a template still refuses, try another build of the model |
| Tool choice or tool calls refused | — | Add `toolCalls: false` to the Model and apply its next version |

### Claude through Claude Code

For a Model on `endpoint: "claude-code:"`. The job's log holds an `upstream` record for each
request Anthropic received, with its status, and a `connection` record for each connection
Claude Code asked for.

| Symptom | Class | What to do |
|---|---|---|
| The reason names two versions | `policy` | The `claude` on drome's `PATH` isn't the Model's `claudeCode.version`. Link that version into `/usr/local/bin/claude`, or apply the Model's next version naming the one you have |
| No `upstream` record, or a 401 | `policy` | Not signed in, or the login was refreshed elsewhere and is no longer valid. Copy a fresh `.credentials.json` into `<state>/claude-code/` |
| "claude could not be run from drome's PATH" | `policy` | The service's `PATH` doesn't reach it. Link it into `/usr/local/bin` ([Installation](Installation#optional-claude-through-claude-code)) |
| 429 or 529 | `transient` | Anthropic is busy, or your subscription's limits are reached. Retried by the policy |
| Prompt too long | `capability` | The context outgrew the model. Lower the node's context budget, or add a larger model to the pool |
| Refused `connection` records to `api.anthropic.com` | — | Expected. Claude Code tries extra connections; drome refuses them, and requests still go through drome |

## Checks

**A Check fails to start.** Its image must already be in containerd's namespace `drome`, since
Checks don't pull images:

```bash
sudo ctr -n drome images pull docker.io/library/python:3.13-slim
```

**A Check fails, and you want to know why.** Whatever it printed is kept as the check's detail.
It shows in the attempt's log, and in the next attempt's context with `seeFailure`. A Check
reads the output at `/run/drome/output` and has no network.

## Restarts

Restarting drome is safe. The same `drome serve --state <dir>` recovers before it answers
anything:

- A call that was in flight is closed, and its derivation is re-derived.
- An effect whose outcome is unknown is never repeated blindly. It becomes a question for a
  person.
- Units left over from the previous run are cleaned up in the background.

## Known open issues

| Issue | What |
|---|---|
| #197 | An outside model's call entry in the catalogue doesn't carry `outside-provenance`, though its output does. Planned for the next fixes batch |

Not yet specified, so not available:

- event triggers for Schedules (only time and manual triggers exist)
- custom manifest kinds
- tools reached by any means other than MCP (`mcp://`) and drome's own ssh Tool (`drome:ssh`)

Everything found while running the [Tutorials](Tutorials), and how each finding was resolved,
is in `test/examples/FINDINGS.md`.
