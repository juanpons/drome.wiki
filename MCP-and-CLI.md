# MCP and CLI

drome has three surfaces: the **MCP server**, the **CLI** and the **Python client**. All three
call the same API on drome's Unix socket and hold no rules of their own. Any refusal comes from
drome itself, with every reason, whichever surface you use.

drome knows who you are from the Unix user that runs the CLI or MCP server. Some calls are the
owner's alone: approving outside Tools and Models, `endpoint_models`, declaring Projects and
writing the `shared` project.

## At a glance

| What | MCP tool | CLI command |
|---|---|---|
| Submit manifests | `apply` | `drome apply <file>...` |
| Read a job | `view` (`job`) | `drome view <job>` |
| Read a schedule | `view` (`schedule`) | `drome view <name> --schedule` |
| Cancel a job or a schedule | `cancel` | `drome cancel <job>`, `drome cancel <name> --schedule` |
| Suspend | `suspend` | `drome suspend <job>`, `drome suspend <name> --schedule` |
| Resume | `resume` | `drome resume <job>`, `drome resume <name> --schedule` |
| Fire a manual schedule | `fire` | `drome fire <name>` |
| An artifact, or a receipt | `artifact` | `drome artifact <digest> [--receipt]` |
| A call's execution detail | `detail` | `drome detail <job> <call>` |
| Open questions and requests | `requests` | `drome requests` |
| Respond to one | `response` | `drome response <job> <question> <response>` |
| Approve a Tool, Model, Conversation or Schedule | `approve` | `drome approve <kind> <name> [<version>]` |
| Withdraw an approval (owner only) | `withdraw` | `drome withdraw <kind> <name> [<version>]` |
| List approvals | `approvals` | `drome approvals [--all]` |
| What is declared | `objects` | `drome objects [--all]` |
| What runs: jobs and schedules | `views` | `drome views [--all]` |
| Delete a declared object (owner only) | `delete` | `drome delete <kind> <name>` |
| Move a declared object to `default` (owner only) | `move` | `drome move <kind> <name> --project <p>` |
| Read one declared object | `object` | `drome object <kind> <name> [<version>]` |
| Join or leave a conversation | `join`, `leave` | `drome join`, `drome leave` |
| Post to a conversation | `post` | `drome post <conversation> <text>` |
| Read a conversation | `messages` | `drome messages <conversation>` |
| Add items to a Dataset | `dataset_import` (one text, up to 1 MiB) | `drome dataset import <name> <folder\|file>...` |
| Ask a model server for its models | `endpoint_models` | `drome endpoint-models <url>` |
| Agent Skills, drome's and installed tools' | `skills` (plus resources) | `drome skill get <name>` |
| Install a tool that brings its template (owner only) | `install` | `drome install <endpoint>`, `drome install --image <image> -- <command>` |
| The calls you may make, or the direct calls made | `calls` | `drome calls [--made]` |
| Call a tool, with no job | `call` | `drome call <tool>.<call> [<file>]` |
| Store a Secret | — (on purpose) | `drome secret set <name> --stdin` |
| Version and built areas | `build` | `drome build` |
| Hosts: CPUs, memory, disk, GPUs, and what is free | `hosts` | `drome hosts` |

`drome secret set` has no MCP tool on purpose, so a secret's value never passes through a model
session. How to paste one, and finish with Ctrl-D, is in
[Storing a secret](Concepts-and-Manifests#storing-a-secret).

## The MCP server

Run with `drome [--socket <path>] mcp`, over stdin and stdout. It speaks MCP protocol revision
2025-06-18 and offers tools and resources (the Agent Skills' files at `skill://<name>/<path>`).
Every tool returns drome's JSON answer as text. A refusal comes back as an `isError` result:
`{"error": "<code>", "reasons": [...]}`.

### `apply`

Submits one or more manifests, as YAML or JSON text. Separate several objects with `---`.

| Argument | Type | |
|---|---|---|
| `manifests` | string | required |

Each object is answered `registered` (most kinds) or `admitted` (a Job, with its job id), or
`refused` with every reason. **Pass the job id that `apply` returns to `view`, not the
manifest's name.**

### `view`

Reads a job or a schedule. Name exactly one of them.

| Argument | Type | |
|---|---|---|
| `job` | string | a job id |
| `schedule` | string | a schedule's name |
| `show` | string | for a job: `all` (default), `state`, `status`, `result`, `report` or `log` |
| `after` | integer | for `log`: records after this sequence number; for a schedule: firings after this number |
| `wait` | integer or boolean | for a schedule: hold up to this many seconds (at most 300) until a new firing comes. For a job with `show: status`: `true` holds the call until a node's state changes or the job ends, 30 seconds at most, then answers with the status as it is; call it again to keep following. A client that declares MCP tasks is given a task instead |

What each part of a job holds:

- `state`: the job's state.
- `status`: its nodes by state, its spend, its open questions and the digests it references.
  No content.
- `result`: what a finished job delivers.
- `report`: a summary of the job's run and spend.
- `log`: its records.
- `all`: every part under its name. A part drome refuses holds that refusal.

A schedule shows its versions, its state (`active`, `suspended` or `cancelled`) and its
firings, each with the job it admitted.

### `cancel`

Cancels a job, or ends a schedule for good. Name exactly one: `job` or `schedule`.

- A cancelled job stops its running attempts and closes their requests.
- A cancelled schedule fires no more and refuses every later operation. A job it already
  admitted runs on; cancel that job by its id. A cancelled schedule's name stays taken until
  you [`delete`](#delete) it.

### `suspend` and `resume`

| Argument | Type | |
|---|---|---|
| `job` or `schedule` | string | exactly one |
| `deadlineSeconds` | integer | for a job: a new deadline, that many seconds from now |

**For a job:**

- `suspend` starts no new attempt until the job is resumed. What is running finishes, and open
  questions stay open.
- The job's deadline keeps running unless `deadlineSeconds` sets a new one.
- `resume` starts what the suspension kept waiting.

**For a schedule:**

- While suspended, it fires no jobs. A firing due during the suspension is skipped.
- `resume` makes it fire again at its next due time.

### `fire`

Fires a schedule's manual trigger now, as a person of its project. Takes `schedule`. The firing
passes every check a timed one does: overlap, period budget. A schedule with no manual trigger
refuses it with `not-manual`.

### `artifact`

Gets an artifact's bytes by digest. With `receipt: true`, it returns the receipt of a delivered
result instead: what established it, and what was not checked.

The digest is its 64 hexadecimal characters, alone or after `sha256:`, which is how `call` and a
tool's result name an artifact. Every read by digest takes both forms: this tool, `drome
artifact`, the API and the Python client.

What the tool gives depends on the bytes:

| The bytes are | The tool gives |
|---|---|
| Text (UTF-8) | The text |
| A JPEG, PNG, GIF or WebP picture | One image block, which your assistant sees as a picture |
| Anything else | A JSON object with `sha256`, `size` and the bytes as `base64` |
| A picture or anything else above 8 MiB | The error `too-large`, with `limit` and `size` |

`drome artifact` and the API give bytes of any size.

| Argument | Type | |
|---|---|---|
| `digest` | string | required |
| `receipt` | boolean | |

### `detail`

Gets the execution detail of one call: every message sent to and received from the model or
tool. Takes `job` and `call`.

### `requests`

Lists the open questions you may respond to, oldest first, and whether any is pending. (Before
area 4.8 this was `inbox`.) Each entry names its job, node and question, whom it is offered to
(`to`: `session`, `owner` or `person`), what is `needed` and `why`, its `options`, and `expects`:
a JSON Schema the response must meet, or null.

| Argument | Type | |
|---|---|---|
| `after` | integer | entries after this sequence number |
| `wait` | integer | hold up to this many seconds (at most 300) until one comes |
| `as` | string | `session`: the requests offered to your session; `owner`: those offered to you or a person; left out: both |

A **request** is a question a node asks on purpose, of your session or of you (see
[Questions and requests](Concepts-and-Manifests#questions-requests-and-approvals)). A request to
the session that the session doesn't respond to in time passes to you.

### `response`

Responds to a question. (Before area 4.8 this was `answer`.)

| Argument | Type | |
|---|---|---|
| `job`, `question` | string | required |
| `response` | string | required. For an approval, `allow` allows and anything else denies. Any other question takes text; a request with `expects` takes JSON that meets it |
| `note` | string | optional |
| `as` | string | `owner` or `session`. Through MCP, left out means the session; on the CLI and in Python, you |

- **As the session**, it may respond only to a request offered to the session. drome reads the
  session's response as untrusted.
- **As the owner**, you may respond to any question. A session uses `as: owner` only when you
  said so in chat, and only with your own words, unchanged.

Refusals include `reserved-for-person` (only a person may answer this), `not-offered` (the
request is offered to someone else), `bad-response` (doesn't meet `expects`) and
`response-too-long` (past the policy's spill limit). A refused response records nothing, and the
question stays open.

### `approve` and `approvals`

`approve` records the owner's approval for one of these:

- a Tool or Model from outside the trust boundary, for one project, bound to that version's
  digest
- a Conversation that declares `outside: true`, held by an agora that is not in your custody,
  for one project, bound to its latest version's digest
- a Schedule version that the scheduling agent declared

| Argument | Type | |
|---|---|---|
| `kind` | string | `Tool`, `Model`, `Conversation` or `Schedule` |
| `name` | string | required |
| `version` | integer | default: the latest |
| `project` | string | default: your only project; a Schedule takes none |

Your consent at the harness's permission prompt *is* the approval, so a session must ask you
first. `approvals` lists the approvals that stand: kind, name, version, digest, project, by whom
and when. With `all`, it lists those ended too, each with `ended`: when, by whom, and why
(`withdrawn`, `deleted`, or `moved` for an object moved out of `shared`).

### `withdraw`

The opposite of `approve`, and the owner's alone. It takes the same arguments, and ends the
standing approval of a Model, Tool, Conversation or Schedule version. Refused `not-approved`
where no approval of that version stands.

- **It holds at once.** A new job that needs the object is refused as if it had never been
  approved. For a job that is running, the next request of that Model, call of that Tool, or
  post to or read of that Conversation is not sent: the attempt fails with
  `approval-withdrawn` and its node is `blocked`, with a question for you.
- **To go on**, approve the object again and answer that question `retry`.
- **A Schedule** whose version's approval is withdrawn fires no more until a version is
  approved. A job it already admitted runs on.

### `objects` and `object`

drome has two listings, named like their reads: `objects` lists what is **declared** and
`object` reads one; [`views`](#views) lists what **runs** and `view` reads one. A Schedule is
in both.

`objects` lists everything your project can use: the objects in your project, in `shared`, and
drome's built-in Checks (project `drome`). Each entry is `{kind, name, project, version}`, at its
newest version. No entry holds a spec, so no Secret's value.

| Argument | Type | |
|---|---|---|
| `kind` | string | only this kind, such as `Model`, `Check` or `Project` |
| `project` | string | default: your only project |
| `all` | boolean | also list deleted objects, each with `deleted`: `{"at"}` |

- A deleted object is left out unless you pass `all`.
- The kind `Project` lists the declared Projects you are a member of (all of them, for the
  owner), and `object` reads one. A project with no declaration (`default`, `shared`, `drome`)
  has no entry.
- The kind `Import` lists what your project received from another project's export, under
  the name the export declared, at its latest version. A listing with no kind includes them.
  `object` reads one: `{kind, name, project, version, digest, reference, labels, from, at}`,
  where `reference` is `<name>@<version>`, as a job's input pins it, and `from` names the
  exporting project, job and node, and its record. An import is read in your project only,
  never in `shared`.
- The kind `Job` is refused `bad-kind`, naming `views`: jobs are listed there.

`object` reads one object as registered: its kind, name, version, project and spec. A Secret is
read without its value. An unknown object is refused `not-found`.

| Argument | Type | |
|---|---|---|
| `kind`, `name` | string | required |
| `version` | integer | default: the newest |
| `project` | string | read in this project, then in `shared` |

### `views`

Lists what runs in your project: its Schedules, by name, then its jobs, the last admitted
first. It answers `{"views": [...], "truncated": <bool>}`.

- A Schedule's entry holds its `name`, `version`, `state` and, where it has fired,
  `lastFiring`.
- A job's entry holds its `id` (what `view` takes), `name`, `version`, `state` and the time it
  was `admitted`; its `outcome` where it has one, and `schedule` where a firing admitted it.

| Argument | Type | |
|---|---|---|
| `all` | boolean | also list finished jobs and cancelled Schedules |
| `kind` | string | `Job` or `Schedule` |
| `name` | string | an entry's exact name |
| `schedule` | string | only the jobs this Schedule's firings admitted |
| `since` | string | only jobs admitted at or after this time |
| `limit` | integer | the most jobs answered: 100 by default, 1,000 at most |
| `project` | string | default: your only project |

Without `all`, a job that has its outcome and a cancelled Schedule are left out. `truncated` is
`true` when the limit left jobs out.

### `delete`

Ends a declared object, as the owner alone may: a Model, Tool, Check, Policy, Secret,
Conversation, Role, Template, Dataset or Schedule. Arguments `kind`, `name` and `project`. It
can't be undone.

- **Its name is free.** An object applied under it afterwards takes the next version. The
  earlier versions stay readable with `object`, marked `deleted`.
- **No new job may name it**, by its name or with a version.
- **What it held goes with it**: a Secret's values, a Conversation's messages (erased at its
  agora where that is reached; the answer says `erased` or `not-reached`), your approvals of
  it, a started Tool's kept state, and a Dataset's items as
  [Deleting a Dataset](Concepts-and-Manifests#deleting-a-dataset) says.
- **An object in use is not deleted**: refused `in-use`, naming each unfinished job, each
  Schedule not cancelled and, for a Policy, each Project that names it. A Secret is the
  exception: it can be deleted while a Tool names it, and that Tool's next call then fails.
- **A Schedule** must be cancelled first. Deleting it then frees its name, which `cancel` alone
  does not.
- **A Project** is deleted once it holds nothing live. It is refused `in-use` while it holds an
  object that is not deleted, a job that has not finished, or while another Project accepts
  exports from it; the refusal names each, so you can read from it what is left to do. Delete
  each object, or move it to `default` with `move` to keep it. If the Project names a Policy of
  its own, apply a version of the Project without it first. Its finished jobs, results and
  spend stay readable, to the owner alone. **Its name stays taken**: no Project is applied
  under it again. `default`, `shared` and `drome` are refused `built-in`.
- Refused `not-the-owner` for anyone else, `built-in` for an object of the project `drome`, and
  `not-deletable` for a Job (cancel a job instead) or an Import (what a project received is
  kept).

### `move`

Takes a declared object out of its project and into `default`, as the owner alone may: a Model,
Tool, Check, Policy, Role, Template, Dataset or Conversation. Arguments `kind`, `name` and
`project`, the project it is in. Use it to keep an object when you empty a Project.

- **It keeps what it had**: its versions with their numbers, a Dataset's items, a
  Conversation's messages, a started Tool's kept state, a Model's record of the job that
  registered it, and your approval of it for the project it leaves, which then stands for
  `default`.
- **An object of `shared` loses its approvals**: each one, for whichever project, ends with
  the move, listed by `approvals` with `all` as `moved`. Approve it for `default` afterwards
  if it is wanted there.
- **Where it was**, its versions stay readable with `object`, marked `moved`, and its name is
  free.
- **Every user is a member of `default`** until a Project of that name is declared, so the
  object is then theirs to name. Its labels go with it.
- **A Model or Tool that names a Secret** names, after the move, a Secret of `default`: set one
  of that name there.
- Refused `in-use` as a delete is, `name-taken` where `default` holds or has held an object of
  that kind and name, `already-there` for an object of `default`, and `not-movable` for a
  Secret (set its value again where it is wanted), a Schedule (cancel and delete it), a
  Project, a Job or an Import.

### `join`, `leave`, `post` and `messages`

These tools let you, and the session driving drome for you, take part in a
[Conversation](Concepts-and-Manifests#conversation).

| Tool | Arguments | What it does |
|---|---|---|
| `join` | `conversation`, `as` | `as: session` (default) joins the session; `as: owner` joins you |
| `leave` | `conversation`, `as` | The same, to leave |
| `post` | `conversation`, `text`, `as` | Posts a message, signed `[session]` or `[owner]`. Refused with `not-joined` unless whoever it is posted as has joined |
| `messages` | `conversation`, `after`, `wait` | Messages after a sequence number, each with its time and poster; `wait` holds up to 300 s for a new one |

A session may use `as: owner` only when you have said so in chat, and may post as owner only
your own words, unchanged.

### `dataset_import`

Adds one item to a Dataset, as you. drome answers the item's digest (the SHA-256 of its bytes),
the Dataset, the version the import made and the item's number. An item is never changed: a
Dataset only gains items.

| Argument | Type | |
|---|---|---|
| `dataset` | string | the Dataset's name |
| `text` | string | the item, as UTF-8, at most 1 MiB |

A larger text is refused `too-large`, with the limit and its size, and nothing is sent. Add a
larger item, or a folder, with `drome dataset import`.

### `endpoint_models`

Asks a model server what it serves. drome sends `GET <url>/models` from **its own host**, so
`127.0.0.1` means drome's host. It returns the model ids and the server's whole answer. Owner
only.

| Argument | Type | |
|---|---|---|
| `url` | string | the base URL, such as `http://127.0.0.1:8093/v1` |
| `credential` | string | a Secret's name, never its value |
| `project` | string | default: your only project |

### `skills`

Lists the Agent Skills drome serves, its own and those of the installed tools of your projects
(each such entry names its `tool`). See [Skills](Skills).

With `uri`, a file's URI as an entry lists it, it answers that one file: `uri`, `sha256`, `size`
and its `text` (or `base64` for bytes that are not UTF-8). This is for a client that is passed a
server's tools and not its resources.

### `install`

Owner only. Takes `endpoint`, or `image` and `command`, and `name`, `project`, `credential`,
`outside`, `keep`, `stateMiB` and `spec` (the rest of the server's part). Reads the tool's
`drome://tool.yaml` and skills and applies a Tool from them; answers `{tool, project, version,
calls: [{name, class, riskClass}], skills}`. See
[Installing a tool](Concepts-and-Manifests#installing-a-tool).

### `calls` and `call`

`calls` (`project`, `made`) lists the calls you may make, each `<tool>.<call>` with its class,
risk class, description and parameters; with `made` `true`, the direct calls made in the
project, each with its caller, time and outcome. `call` takes `call` (`<tool>.<call>`),
`arguments` and `project`, and answers the direct call's `id`, the Tool's version and the
result; or `id`, and `cancel`, for a long call. See
[A session calls a tool](Concepts-and-Manifests#a-session-calls-a-tool-calls-and-call).

### `build`

Returns drome's version, whether it holds test seams, and the areas it has built.

### `hosts`

No arguments. Returns `{"hosts": [...]}`: each host's `name`, `cpus`, `memoryMiB` and `diskMiB`,
its GPUs (each with `index`, `kind`, `backend`, `libraries` and `facts`) and what is `free` now.
It says what a host offers, not what runs there, so memory that other services on the host are
using still counts as free. Use it to size a node's `resources`.

```json
{"hosts":[{"name":"homelab","cpus":18,"memoryMiB":96112,"diskMiB":1469651,
  "gpus":[{"index":0,"kind":"arc","backend":null,"libraries":[],
    "facts":{"driver":"i915","kernel":"6.8.0-147-generic","vendor":"0x8086","device":"0x7d55"}}],
  "free":{"cpus":18,"memoryMiB":96112,"diskMiB":1469651,"gpus":[0]}}]}
```

## The CLI

```
drome [--socket <path>] <command>
```

| Command | Notes |
|---|---|
| `drome apply <file>...` | One or more manifest files |
| `drome view <job> [--show <part>] [--after <seq>] [--follow]` | `--follow` streams the job's records as they are written, until it ends |
| `drome view <name> --schedule [--after <firing>] [--wait <seconds>]` | |
| `drome cancel <job>` / `drome cancel <name> --schedule` | |
| `drome suspend <job> [--deadline <seconds>]` / `drome suspend <name> --schedule` | |
| `drome resume <job> [--deadline <seconds>]` / `drome resume <name> --schedule` | |
| `drome fire <name>` | |
| `drome artifact <digest> [--receipt]` | |
| `drome detail <job> <call>` | |
| `drome build` | |
| `drome hosts` | The same answer as the `hosts` tool, on one line |
| `drome requests [--after <seq>] [--wait <seconds>] [--as session\|owner]` | |
| `drome response <job> <question> <response> [--note <text>] [--as owner\|session]` | Responds as you unless `--as session` |
| `drome join <conversation> [--session]` | Without `--session`, you join; with it, you let your session in |
| `drome leave <conversation> [--session]` | |
| `drome post <conversation> <text>` | Posts as you, signed `[owner]` |
| `drome messages <conversation> [--after <seq>] [--wait <seconds>]` | |
| `drome approve <kind> <name> [<version>] [--project <p>]` | |
| `drome withdraw <kind> <name> [<version>] [--project <p>]` | The owner only |
| `drome approvals [--all]` | `--all` adds the approvals that ended |
| `drome objects [--kind <k>] [--project <p>] [--all]` | `--all` adds deleted objects |
| `drome views [--all] [--kind <k>] [--name <n>] [--schedule <s>] [--since <time>] [--limit <n>]` | Jobs and schedules; `--all` adds finished jobs and cancelled Schedules |
| `drome delete <kind> <name> [--project <p>]` | The owner only; can't be undone. A Project names no project |
| `drome move <kind> <name> --project <p>` | The owner only; moves the object to `default` |
| `drome object <kind> <name> [<version>] [--project <p>]` | |
| `drome skill get <name>` | Writes a tar of the skill to stdout |
| `drome install <endpoint> [--name <n>] [--project <p>] [--credential <secret>] [--outside] [--keep] [--state-mib <n>] [--spec <file>]` | The owner only. `drome install --image <image> [...] -- <command>...` for a server drome starts |
| `drome calls [--project <p>] [--made]` | |
| `drome call <tool>.<call> [<file>] [--project <p>]` / `drome call --id <id> [--cancel]` | The arguments are one JSON object in the file |
| `drome dataset import <name> <folder\|file>...` | One version holding every file as an item, with its path from the current directory; unchanged files skipped, changed ones corrections. All or nothing (exit 2 for a file it can't read, 1 for a refusal). See [Adding items](Concepts-and-Manifests#adding-items-to-a-dataset) |
| `drome endpoint-models <url> [--credential <secret>] [--project <p>]` | |
| `drome secret set <name> --stdin [--project <p>]` | Reads the value from stdin (paste it, Enter, then Ctrl-D); answers name, version and project, never the value. See [Storing a secret](Concepts-and-Manifests#storing-a-secret) |
| `drome tool spec` | Prints the tool specification this build was made with (`specs/TOOLS.md`, rules T-1 to T-17) |
| `drome tool check <endpoint> [--call <tool> <file>] [--artifact <argument>]` | Checks a tool server at `mcp://host:port/mcp` against the specification, with no drome serving. One line per rule: `pass`, `fail` with what was seen, or `skipped` with why. `--call` also makes that call, with the arguments in the file, to try long calls and cancellation; `--artifact` sends a file of the check's own as that argument. A server that asks for a token is given the one in the environment variable `DROME_TOOL_CREDENTIAL`, as a bearer. Exits 0 when no rule failed |
| `drome tool check --image <image> [--namespace <namespace>] [--call ...] [--artifact ...] -- <command>...` | The same for a server drome would start: runs the command from the image and speaks MCP on its standard input and output. The image is read from containerd's namespace `drome`, or from the one `--namespace` names. With `--namespace`, the check removes at its end everything it made there, including the layers it unpacked, and doesn't touch the namespace `drome`. If the check is killed, a container it left stays until you remove it |
| `drome mcp` | The MCP server |
| `drome serve --state <dir> [options]` | drome itself; see [Installation](Installation#drome-serve-options) |

Each command prints drome's JSON answer on stdout, including a refusal. Exit status:

| Code | Meaning |
|---|---|
| 0 | Success. For `apply`, every object admitted or registered. For `requests`, whether or not an entry came, so a script can loop on it |
| 1 | drome refused |
| 2 | Usage error, or a refusal by the CLI itself, such as `view` naming both a job and a schedule |
| 3 | The socket was not reached |

## Python

`drome.Client(socket="/run/drome/api.sock")` has a method for each operation above, under the
same names: `apply`, `view` (with `follow=True` to stream), `cancel`, `suspend`, `resume`,
`fire`, `artifact`, `detail`, `requests`, `response`, `approve`, `withdraw`, `approvals`,
`objects`, `object`, `views`, `delete`, `join`, `leave`, `post`, `messages`, `skills`, `skill_file`, `install`, `calls`, `call`, `endpoint_models`,
`set_secret`, `build` and `hosts`. Where the MCP tool takes `as`, the method takes `as_`.

It also reaches API calls the other two surfaces don't expose:

| Method | What it reads or does |
|---|---|
| `labels(digest)`, `lineage(digest)` | An artifact's labels, and what it was made from |
| `rebuild(job, call, upstream=None)` | A model request as drome sent it, byte for byte; with `upstream=n`, for a [Claude Code](Concepts-and-Manifests#claude-through-claude-code) call, the n-th request Anthropic received, credentials redacted |
| `question(job, q)`, `pass_question(job, q)` | One question; pass it on along its route |
| `rederive(job, node)`, `cancel_node(job, node)` | Re-run or cancel one node |
| `import_artifact(dataset, data)`, `dataset(name)`, `dataset_version(...)`, `dataset_item(...)` | Datasets |
| `projects()`, `project(name)`, `imports(project)`, `import_record(project, name)` | Projects, and what crossed into one, with every version of an import |
| `detail_hosts(project)` | The hosts that keep a project's execution detail, with how many calls each holds |
| `units(job)` | Every unit drome started for a job: its attempt, role, image digest and state |
| `policy(name)`, `role(name)`, `template(name)`, `conversation(name)` | Declared objects |
| `registrations(...)` | Registered Model and Skill versions |
| `gpu_probes()`, `clear_gpu_probe(probe)` | [GPU probe](Tools#the-gpu-probe) results; clearing one is the owner's |
| `erase(principal)`, `erasure(id)`, `erasures()`, `releases(principal)` | Erasure and release of a principal's data |

A refusal is raised as `drome.Refused`, carrying drome's reasons. A socket that does not
answer is raised as `drome.NotReachable`. `apply()` returns each object's answer instead of
raising, since a refused object is an answer about that object.
