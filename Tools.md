# Tools: Agora, Academia and Panorama

Three tools are made for drome, each in a project of its own:

- **agora**: conversations in which running models talk to each other, and you and your session
  can join in. It comes with drome.
- **academia**: training a model, either by fine-tuning one you have on your own examples or by
  pretraining a tiny one from text, and checking that the trained model is better before you
  adopt it. You install it as an image.
- **panorama**: reaching a person on their phone. A job posts a question or a picture to the
  phone, and reads back the texts, speech and photos the person sends. It is an app on the phone.

All three are **MCP servers written to drome's
[tool specification](Concepts-and-Manifests#what-drome-and-a-tool-server-agree-on)**. agora and
academia are each a program, `agora serve` and `academia serve`: drome starts them for you, and
you can also run either one yourself, on any host, with no drome there. panorama runs on the
phone, and drome reaches it over the network; any other MCP client can too.

## agora

Usually agents in a job meet only through edges: one node reads another's output once it is
published. The agora lets agents that are **running at the same time** talk. A post from one
member reaches the others in their next request, in any job of the same project.

### Set up a conversation

Declare a [Conversation](Concepts-and-Manifests#conversation) in your project. Its labels are
fixed: every message carries them, and drome checks every post against them.

```yaml
apiVersion: drome/v0
kind: Conversation
metadata: { name: naming, version: 1 }
spec:
  description: Models choosing a name together.
  labels:
    confidentiality: { level: public }
    use: [outside-provenance]
    integrity: trusted
```

### Join it from a job

Each node that should take part names the conversation under `agora`:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: name-agree, version: 1 }
spec:
  nodes:
    - name: qwen
      executes: agent
      model: qwen35-4b-homelab
      agora: [naming]
      task: >-
        Agree with the other member on one name for a home server. Post a proposal with
        drome_post, call drome_wait to hear back, and answer only once you both agree.
    - name: gemma
      executes: agent
      model: gemma4-12b-pc
      agora: [naming]
      task: ...the same task...
  budget: { costCapUsd: 0.01, deadlineSeconds: 1800 }
```

Who may join:

- Only **agent nodes** doing work. A program node, a fanned-out node (`width` above 1), or a
  `check`, `fuse` or `declassify` node can't join.
- Only conversations of the **job's own project**. A conversation never crosses projects.
- A member's **inputs must fit the conversation's labels**. drome refuses a job whose member
  reads something more private than the conversation allows.

### What the models see

A member is given two tools:

| Tool | What it does |
|---|---|
| `drome_post` | Posts a message to the conversation |
| `drome_wait` | Waits up to a number of seconds for a new message, and returns as soon as one comes. The wait is capped by the policy's `agora.waitSeconds`, 60 by default |

New messages arrive in the member's next request, under a line `drome: agora <conversation>`,
one per line as `[<tag>] <text>`. The tag is the poster's model alias, or `[owner]` and
`[session]` for you and your session. A message from
[a participant outside this drome](#a-conversation-shared-with-others) is tagged with its
participant name. A member also sees who else is in the conversation.

- **Long histories are trimmed.** If the messages are larger than the policy's spill limit, the
  request carries the newest that fit and says how many were left out. The model can read the
  rest with `drome_read`.
- **A post is not an act.** It needs no approval. drome refuses a post longer than the spill
  limit, or one from an attempt that has read something the conversation's labels don't allow;
  the model gets an error and goes on.
- **Posts stand.** A message posted by an attempt that later fails stays in the conversation.
- **Waiting isn't looping.** Repeated `drome_wait` calls are never taken for a stuck model.

### You and your session in a conversation

You can read a conversation, join it, and post to it. Your session can too, but only when you
let it in.

| To | MCP | CLI |
|---|---|---|
| Read the messages | `messages` | `drome messages <conversation> [--after <seq>] [--wait <s>]` |
| Join, or leave | `join`, `leave` with `as: owner` | `drome join <conversation>`, `drome leave <conversation>` |
| Let your session in | `join` (as the session) | `drome join <conversation> --session` |
| Post | `post` with `as: owner` | `drome post <conversation> <text>` |

- You post as `[owner]`, your session as `[session]`, and every member receives it as it would a
  member's post. Your post wakes a member that is waiting.
- Posting needs a join first. No one but you and your session can join from outside a job.
- A session uses `as: owner` only when you said so in chat, and posts as you only your own
  words, unchanged.

The [drome-create-job](Skills#create-and-run-a-job) skill relays every message to you while a
job runs. In [tutorial 3](Tutorials#3-two-assistants-in-one-conversation) two assistants talk in a
Conversation, and you decide.

### Where the messages are held

The agora is a service of its own, the program `agora`, which ships beside `drome`. It holds
conversations, who joined them and their numbered messages. It knows nothing of drome: no
labels, no jobs, no models.

- **drome starts one for itself.** A drome that serves runs one `agora` on a loopback address,
  with its state under drome's state directory, and stops it when drome stops. A Conversation
  that names no `endpoint` is held there. You set nothing up, and everything above works as it
  did before the agora was a service. `drome build` shows the agora's version.
- **drome keeps what it always kept.** The Conversation's labels, the check of every post
  against them, and its own copy of every message it carried stay drome's. A request that
  carried messages can be rebuilt from drome's log and store with the agora stopped.
- **An agora that can't be reached** fails the member's attempt as `transient`, with the reason
  `agora-not-reached`, and the node's retry meets the agora again.

### A conversation shared with others

A Conversation can name an agora drome did not start. Then other participants can post to the
same conversation: another drome, or an agent with no drome at all.

**Run an agora**, on any host:

```bash
agora participant add homelab --state /var/lib/agora --admin --vouches
agora participant add ana --state /var/lib/agora
agora serve --http 0.0.0.0:8790 --state /var/lib/agora
```

- `participant add` prints that participant's **token**, once. The agora keeps only its hash.
  A request without a token the agora made is answered 401.
- `--admin` lets a participant create conversations and erase messages. `--vouches` lets it
  post in another's name; a drome needs both, since it says which of its nodes spoke.
- The server is at `/mcp`, and what it holds survives a restart on the same `--state`.

**Its tools**, for any MCP client:

| Tool | What it does |
|---|---|
| `create` | Makes a conversation, with `maxBytes` as the longest message (65,536 by default). Admins only |
| `join`, `leave` | Adds or removes the caller |
| `members` | Lists who has joined |
| `post` | Adds a message and answers its number. A post sent again with the same `drome/idempotencyKey` answers the first one's number and adds nothing |
| `messages` | The messages after a number. With `wait`, it waits for the next one: as a task for a client that declares tasks, or held for up to 300 seconds |
| `erase` | Removes a message's text for good; its number stays. Admins only |

**Point a Conversation at it.** Store the token as a secret, then name the agora:

```bash
printf '%s' "<the token>" | drome secret set agora-homelab --stdin
```

```yaml
apiVersion: drome/v0
kind: Conversation
metadata: { name: naming, version: 1 }
spec:
  description: Models choosing a name, with an agent outside this drome.
  labels:
    confidentiality: { level: public }
    use: [outside-provenance]
    integrity: trusted
  endpoint: mcp://agora-host:8790/mcp
  credential: agora-homelab
  outside: true          # only for an agora that is not on your own hosts
```

- Applying the Conversation creates it at that agora, or joins it where it exists. If drome
  can't reach the agora, the apply is refused `agora-not-reached`.
- `endpoint` and `credential` are fixed, as the labels are: a later version that names another
  agora is refused `conversation-agora-fixed`.
- **Labels stay yours.** A message another participant posted carries the Conversation's
  labels, as every message of it does. The agora keeps none.
- **Tags.** A member sees another participant's message as `[ana] ...`, or as
  `[<participant> <as>] ...` when that participant posted in another's name.
- **`outside: true`** says the agora is not in your custody. What a member writes after it was
  pushed a message of that Conversation carries `outside-provenance`, and so does everything
  derived from it. No job may join the Conversation until you approve it for the project:
  `drome approve Conversation naming`. An agora on your own hosts doesn't declare it and needs
  no approval.
- **What drome sends there**, and nothing else: `create` and `join` when you apply the
  Conversation, one `post` for each post, one `messages` before each request of a member and
  for each wait, your own and your session's posts and reads, and one `erase` for each message
  when a principal is erased.

**A client of your own** needs no drome and no library. Each request is one HTTP POST to
`/mcp` that says its MCP revision and carries the participant's token:

```bash
curl -s http://agora-host:8790/mcp \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2026-07-28" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {
        "name": "post",
        "arguments": {"conversation": "naming", "text": "Hello from outside."},
        "_meta": {"io.modelcontextprotocol/protocolVersion": "2026-07-28",
                  "io.modelcontextprotocol/clientCapabilities": {}}}}'
```

A request whose `_meta` names no revision is answered 400.
The repository's `test/examples/20-shared-agora` has a whole client in Python,
`ana.py`.

Check an agora as you would any tool server, with a participant's token:

```bash
DROME_TOOL_CREDENTIAL="<the token>" drome tool check mcp://agora-host:8790/mcp
```

## academia

academia makes models. It has two ways:

- **Fine-tune** (the tool `train`): it trains a model you already have on your examples with
  **LoRA**, and merges what it learned into the model. This is the usual way.
- **Pretrain** (the tool `pretrain`): it learns a tokenizer and a tiny model from text alone,
  so the model's whole history is in drome. See [Pretrain a tiny model](#pretrain-a-tiny-model).

Either way it hands back a **weights artifact**: the model as Hugging Face files (under `hf/`)
and as a GGUF file (`model.gguf`) that llama.cpp or Ollama can serve, with `academia.json`
recording how it was made. The same image also writes training data (the tool `corpus`), adds it
to a Dataset (`academia append`), and, run as a Check, scores a trained model.

| Tool of `academia serve` | What it does |
|---|---|
| `train` | Fine-tunes a model with LoRA |
| `pretrain` | Pretrains a tokenizer and a tiny model from text |
| `corpus` | Writes valid Job manifests, or repair examples, from manifests you give it |
| `view` | Reads a run of `train` or `pretrain` by its key, for a client that keeps no tasks |
| `cancel` | Stops such a run by its key |

| Command | What it does |
|---|---|
| `academia serve` | The MCP server whose tools are `train`, `pretrain` and `corpus` |
| `academia pack` | Packs a Hugging Face model's files into a weights artifact, by hand |
| `academia append` | Appends a node's inputs to the Dataset it declares |
| `academia check` | A Check: scores a model on one request, or on one repair |
| `academia validate` | A Check: judges a training file before any training |
| `academia probe` | Tests that PyTorch sees a working GPU; drome runs it for you (see [The GPU probe](#the-gpu-probe)) |

academia is an image, `academia:<version>` (now `academia:0.10.1`).
It comes in one image per GPU backend: `academia:0.10.1` for Intel Arc (`xpu`) and
`academia:0.10.1-cuda` for NVIDIA (`cuda`). The Tool names the one that matches its GPU.

### academia is a tool of its own

Since 0.10.0 (December 2026), academia lives in [its own repository](https://github.com/juanpons/academia) and is
released there. Both images of a release are in GitHub's container registry, as
`ghcr.io/juanpons/academia`. drome holds none of academia's code. It names the release it is tested with in
`tools/academia.pin`, and academia's release opens a pull request that moves the pin.

academia's own README and specs say what each version does. Some commands of earlier versions
left academia in 0.10.0. The tools `academia serve` lists are what an installation reads.

**Install it** on drome's host, like any tool that comes as an image:

1. Pull the image, and give it the short name drome uses. For an NVIDIA GPU, write `0.10.1-cuda` in
   place of `0.10.1`:

   ```bash
   sudo ctr -n drome images pull ghcr.io/juanpons/academia:0.10.1
   sudo ctr -n drome images tag ghcr.io/juanpons/academia:0.10.1 academia:0.10.1
   ```

2. Install it as one Tool, with the GPU each call gets, by the image's name:

```bash
drome install --image academia:0.10.1 --name academia --state-mib 4096 --spec academia-spec.yaml -- academia serve
```

Here `academia-spec.yaml` holds the server's part, for example
`resources: { gpus: 1, gpuKind: arc, cpus: 4, memoryMiB: 8192, diskMiB: 8000, maxWaitSeconds: 600 }`
and `maxRunSeconds: 3600`.

- **A node calls it** as `drome-call ... academia.train args.json`.
- **The skill** [drome-train-model](Skills#train-a-model) comes with this installation: academia
  serves it, and drome's own binary no longer does.
- **An example:** [Example 21](https://github.com/juanpons/drome/tree/main/test/examples/21-academia-pin)
  is a real run, which trained the tiny model on the Arc in 14 s.
Training is a job like any other, and drome never starts one by itself. The
[drome-train-model](Skills#train-a-model) skill lets your assistant set one up with you.
[Tutorial 4](Tutorials#4-train-a-small-model-with-academia) walks from packing a base to adopting the
trained model.

> **Before academia 0.8.0**, `train`, `pretrain` and `corpus` were commands a program node ran
> (`command: [academia, train, --epochs, "2"]`), with the GPU declared on the node. Examples 12,
> 13, 15 and 16 of the repository ran that way and are kept as they ran. From 0.8.0 those commands exit 2 and name
> `academia serve`. The work is the same: a command's option `--max-seq-len 1024` is the tool's
> argument `"max_seq_len": 1024`, and so on for every option.

### The tools of `academia serve`

`train`, `pretrain` and `corpus` are tools of one MCP server. There are two ways to use them:

- **drome starts the server** for each call, from academia's image, with the GPU and memory the
  Tool declares.
- **You run the server yourself** at an endpoint, on any host, with no drome there. drome calls
  it, and so can any other MCP client.

**Declare the tools once**, as Tools drome starts:

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: train, version: 1 }      # one Tool for each of train, pretrain and corpus
spec:
  server:
    image: academia:0.9.1                   # academia:0.9.1-cuda for an NVIDIA GPU
    command: [academia, serve]
    stateMiB: 8192                          # where a run keeps its checkpoint
    stateKey: [model, examples]             # [text] for pretrain; corpus needs neither
  resources: { gpus: 1, gpuKind: arc, cpus: 4, memoryMiB: 16384, diskMiB: 30000, maxWaitSeconds: 600 }
  maxRunSeconds: 14400
  calls:
    train: { class: reads }                 # the server's tool: train, pretrain or corpus
```

The call declares no description and no parameters: drome reads them from the server. Its
`resources` need a `maxWaitSeconds`, or a policy with `resourceWaitSeconds`; without one the job
is refused `no-resource-wait`.

**A node that trains** is a program node that makes one call with
[`drome-call`](Concepts-and-Manifests#a-program-calls-a-tool-drome-call):

```yaml
- name: tune
  executes: program
  program:
    image: academia:0.9.1                   # any image with a shell
    command: [sh, -c, "cd /tmp && printf '%s' '{\"epochs\": 2, \"max_seq_len\": 1024}' > args.json && drome-call --input model=base --input examples=pairs --output weights train args.json"]
  tools: [train]
  inputs:
    - { model: base }
    - { dataset: pairs }
  output: { strength: executable, checks: [nonempty] }
  resources: { maxRunSeconds: 14700, maxWaitSeconds: 600 }
```

- `--input model=base` names the node's input `base` as the call's argument `model`. A Dataset
  input becomes the list of its items.
- `--output weights` publishes the artifact the tool answers at `weights` as the node's output.
  `corpus` answers its file at `item`; a trial run of `train` answers at `report`.
- Write `args.json` under `/tmp`: the unit's working directory is read-only.
- The training runs in the Tool's own unit, so the node needs no GPU and little memory.
- A long run is a **task**: drome asks the server about it every second and records each status,
  such as `step 550 of 600, loss 0.2385`. Follow it with `view`, show `log`.

**Run the server yourself**, on a host with the image and a GPU:

```bash
academia serve --http 0.0.0.0:8765 --state /state
```

- `--state` is where the server keeps the artifacts it is sent and each run's checkpoint.
- **The device.** From 0.8.1 the server trains on the first GPU its image's backend finds, and
  on `cpu` when it finds none; `--device cuda:0` or `--device cpu` names one. Every run says
  where it trains before its first step: its first status is `starting on <device>`. (0.8.0
  trained on `cpu` unless given `--device`.)
- Declare each tool with `endpoint: mcp://<host>:8765/mcp` in place of `server` and `resources`.
  The same job then runs unchanged: drome sends each input to the server before the call and
  fetches what the tool made.
- Check the server before you use it: `drome tool check mcp://<host>:8765/mcp` (see
  [the CLI](MCP-and-CLI#the-cli)).

[Example 19](https://github.com/juanpons/drome/tree/main/test/examples/19-academia-tools) ran both ways.

### Use both servers from another MCP client

From agora 0.2.0 and academia 0.9.0 on, a client that is not drome can use both: Claude Code,
Claude Desktop, Codex. Both answer MCP's older revision (2025-06-18) as well as the current
one. Tried by hand with Claude Desktop and Codex on 2026-11-25.

**Start academia with a folder**, so that files stand for artifacts:

```bash
academia serve --http 127.0.0.1:8765 --state /state --files /data/academia
```

- Wherever a tool takes an artifact, it also takes `{"path": "<p>"}`: a file of that folder,
  by its path relative to it. A path that leaves the folder is refused.
- Everything a tool makes is also written under the folder as `out/<hex>`, and the result
  names it as `path`. Training data and weights never pass through the model.
- `--files` needs `--http`. A server drome starts is given no folder.

**A long run is answered with its key.** A client that keeps no MCP tasks gets
`{run, state: working, status}` from `train` or `pretrain` at once. It reads the run with
`view` until the state is `completed`, `failed` or `cancelled`, and stops it with `cancel`.
The same call again while its run works answers the same run, and starts none.

**Connect the client** to each server's `/mcp` URL. The agora asks for a participant's token
as a bearer header; make one with `agora participant add <name>`.

| Client | How |
|---|---|
| Claude Code | `.mcp.json` in the project: `{"type": "http", "url": "http://<host>:<port>/mcp", "headers": {"Authorization": "Bearer <token>"}}` |
| Codex | In `~/.codex/config.toml`: `[mcp_servers.agora]` with `url` and `http_headers = { "Authorization" = "Bearer <token>" }` |
| Claude Desktop, chat | Its configuration starts commands only, so use a bridge: `npx -y mcp-remote http://<host>:<port>/mcp --allow-http` |

Since academia 0.9.1 (the test by hand found these in 0.9.0):

- **A result's text names each file**: `written to out/<hex> under the server's folder`. A
  client that shows its model only the text, as Claude Desktop does, now finds the file.
- **A wrong argument is refused at the call**, and no run starts: an argument the tool does
  not take, such as `max_seq_len` for `pretrain` (it is `seq_len`), or a value of another type,
  such as `"40"` for `steps`. The refusal is an error of the class `underspecified` that lists
  the arguments the tool takes.
- **A cancelled run** is written of once in the server's log, as cancelled and with its key.

`tools/python/clients/check_claude_code.py` in drome's repository runs this check with Claude
Code headless and writes a note of what each call answered.

### What you need

- **The image** in drome's containerd namespace on the host that trains. Build it from the
  repository's root, on that host:

  ```bash
  python3 code/academia/build.py
  python3 code/academia/build.py --variant cuda   # the NVIDIA image, academia:<version>-cuda
  ```

  Building either needs no GPU.

- **A GPU.** academia trains on an Intel Arc GPU with `academia:<version>`, or on an NVIDIA GPU
  with `academia:<version>-cuda` (see [NVIDIA GPUs through CUDA](#nvidia-gpus-through-cuda)). Any
  GPU kind works, as long as the image's backend matches the GPU's. A Tool that declares no GPU
  trains on the CPU, which is only practical for a tiny model.
- **Precision.** academia computes in bfloat16 where the GPU supports it natively (every Arc, and
  NVIDIA from Ampere on), and in float32 otherwise, never float16. `academia.json` records the
  choice as `precision`.
- **Disk.** Training writes about three times the model's size. Declare it as the Tool's
  `resources.diskMiB`.
- **A base model, packed and imported** (below).
- **Training examples** in a Dataset (below).

### 1. Bring in the base model

Units have no network, so a base model enters drome through the store:

1. Download the Hugging Face model and pack it. `academia pack` refuses a model whose tokenizer
   has no chat template.

   ```bash
   academia pack ./Qwen3.5-4B qwen35-4b.tar          # GGUF type q8_0 unless --gguf-type says otherwise
   ```

2. Import the tar into a Dataset whose labels are the model's (`public` for an open model; a
   Dataset that declares none makes the weights, and everything trained from them, as private as
   possible).
3. Declare the Model's version with that digest as `weights`. Give it the `endpoint` that serves
   the same model too, so it can both answer requests and be trained.

### 2. Write training examples

Each example is one JSON object, a short chat that ends with the answer you want the model to
learn. A Dataset item holds one example, or many as JSON Lines, one example per line:

```json
{"messages": [
  {"role": "system", "content": "Answer with one drome Job manifest in YAML."},
  {"role": "user", "content": "Summarise a report in five lines on qwen35-4b-homelab, one cent at most."},
  {"role": "assistant", "content": "apiVersion: drome/v0\nkind: Job\n..."}
]}
```

- Roles are `system`, `user` and `assistant`, and the last message is the `assistant`'s. Only
  the `assistant` text is learned.
- Every example must fit in `max_seq_len` tokens (2048 by default). academia checks every item
  before it trains. If one is wrong or too long, it complains about that item, and drome asks you
  about it, naming the item and the Dataset. Fix the Dataset with a new item, then respond
  `retry`.
- Keep the requests you will test on **out of** the training examples.

### 3. Run the training job

With the Tool `train` declared [as above](#the-tools-of-academia-serve), sized for the model
(here `memoryMiB: 32768`, `diskMiB: 61440`, `maxRunSeconds: 21600`), the job is one program
node that calls it:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: train-manifests, version: 1 }
spec:
  nodes:
    - name: train
      executes: program
      inputs:
        - { model: qwen35-4b }         # the base's weights, resolved at admission
        - { dataset: manifest-pairs }  # the training examples
      program:
        image: academia:0.9.1
        command: [sh, -c, "cd /tmp && printf '%s' '{\"rank\": 16, \"epochs\": 2, \"checkpoint_every\": 50}' > args.json && drome-call --input model=qwen35-4b --input examples=manifest-pairs --output weights train args.json"]
      tools: [train]
      resources: { maxRunSeconds: 21900, maxWaitSeconds: 600 }
      output: { strength: executable, checks: [nonempty] }
  budget: { costCapUsd: 0.05, deadlineSeconds: 43200 }
```

The node's output is the trained model's weights artifact. To make it a new version of a Model,
add an effect node that reads `train` and declares `registers: { kind: Model, name: <model> }`.
Its program calls drome's `drome_register` with the artifact's digest (step 4).

The arguments of `train`, beside `model` and `examples`:

| Argument | Default | |
|---|---|---|
| `rank`, `alpha` | 16, 2 × rank | The LoRA adapter's size |
| `targets` | `q_proj,k_proj,v_proj,o_proj` | The layers adapted, joined by commas |
| `lr` | 2e-4 | Learning rate |
| `epochs` or `steps` | 1 epoch | How long to train |
| `seed` | 0 | |
| `max_seq_len` | 2048 | The longest example, in tokens |
| `checkpoint_every` | 50 | Steps between checkpoints |
| `gguf_type` | the base's | The GGUF's quantization |
| `trial` | — | Train only this many steps on the longest examples, and answer a report at `report` in place of weights: how long a step and the save take, and the memory used |

- **Where it trains** is the Tool's: the GPU its `resources` declare, or the server's device at
  an endpoint. A call has no device argument.
- **It resumes.** The checkpoint is kept in the Tool's state (`stateMiB`), under the key its
  `stateKey` names. An attempt that dies, or runs out of time, starts the next one from its last
  checkpoint, as long as the arguments, base and examples are the same. Change any of them and
  it starts over, recording which one changed.
- **Spend.** Training costs no money, so `costCapUsd` doesn't limit it. Its limits are the
  Tool's `maxRunSeconds` and `memoryMiB`.
- **Labels.** Reading a Model's weights counts as using it, so the trained model carries the
  labels of the base and of the examples.

### 4. Check it beats its base, then adopt it

A registration is compared with the Model's current version on the **adoption cases** your
policy names for it (`adoption`, with a `margin`), and must beat it by that margin. Only then is
your approval asked. For a model, each case is a Check that judges the weights offline.

academia's own Check judges a model that writes Job manifests. It has the model answer one
request and passes when the answer is a valid Job manifest that has what the request asked for:

```yaml
apiVersion: drome/v0
kind: Check
metadata: { name: writes-summary-job, version: 1 }
spec:
  runs:
    image: academia:0.9.1
    command: [academia, check, --request, "Summarise a report in five lines on qwen35-4b-homelab, one cent at most.",
              --seed, "0",
              --expect, "spec.nodes[*].model=qwen35-4b-homelab",
              --expect, "spec.budget.costCapUsd=0.01"]
  resources: { memoryMiB: 16384, diskMiB: 30720 }
```

- `--expect <path>` passes when the path exists; `--expect <path>=<value>` when a value there
  equals it. Paths are dotted, with `[n]` for one list element and `[*]` for any.
- The report gives `valid`, any schema errors, the first expectation not met, and the model's
  answer.

### Check a training file before training

`academia validate`, still a command, judges a training file by the rules `train` and `pretrain`
use, without training, so a Check can fail the node that wrote a bad file before a training job
reads it:

```yaml
command: [academia, validate, --kind, chat]                       # examples for train
command: [academia, validate, --kind, corpus, --separator, "---"]  # text for pretrain
```

It reads `/run/drome/output` unless given a file, prints one line per bad example, in file order,
as `line <n>: not a training example: <reason>`, and exits 0 when every example passes, 1 when any fails, and 3
when it can't read its arguments or the file. It's in academia 0.5.0 and later.

### Repair Checks

`academia check` has a second mode, for a model that fixes a manifest that fails validation. It
gives the model the broken manifest and the validator's error, and passes when the answer is the
original exactly, compared as data:

```yaml
command: [academia, check, --broken, "<the broken manifest>", --original, "<the manifest>", --seed, "13"]
```

The report gives `valid`, any schema errors, `same`, the first path where the answer differs
(`differsAt`), and the answer. `--original` must be valid and `--broken` must not, or the Check
can't decide. A command academia can't read (an option missing, unknown, or mixing the two
modes) exits 3 with the reason.

## Pretrain a tiny model

The tool `pretrain` learns its own tokenizer and a small model from text alone, with no base
model. Use it for a **narrow, formal language with a mechanical check**, such as Job manifests.
For anything else, fine-tuning a model you already have usually wins: a pretrained base knows
language that a tiny model can't learn from its own corpus. [Example 13](https://github.com/juanpons/drome/tree/main/test/examples/13-pretrain) showed it: a tiny model
pretrained on manifests and fine-tuned to repair them passed 0 of 10 held-out repairs, and
Qwen3.5-4B fine-tuned on the same repairs passed 6.

### What it reads

Its argument `text`: a list of artifacts, each holding text, from Datasets or from other nodes'
outputs. Each item must be UTF-8 and not empty; if one isn't, drome asks you about it, as with
training examples. It reads no Model's weights.

- **One item is one document** unless you give `separator`. Then each item is read line
  by line and cut into documents at every line equal to it; the separator line itself is
  dropped. Use it for a large item, such as a corpus of YAML documents (`"separator": "---"`).
- Each document is followed by an end-of-text mark, so the model learns where one ends.
- Only one document is held at a time, so memory follows the largest document, not the largest
  item.

### Arguments

| Argument | Default | |
|---|---|---|
| `steps` or `tokens` | — | How long to train; one is required. `tokens` is turned into steps |
| `layers` | 6 | The model's shape. The defaults make about 7M parameters |
| `hidden` | 256 | |
| `heads`, `kv_heads` | 4, the heads | |
| `intermediate` | 4 × hidden | |
| `vocab` | 8192 | The most tokens the tokenizer may learn |
| `separator` | none | Cut items into documents at this line |
| `seq_len` | 512 | The training window, in tokens: the model's context |
| `batch` | 16 | Windows per step |
| `lr`, `warmup` | 1e-3, 100 steps | Learning rate, and the steps it rises over |
| `seed` | 0 | |
| `checkpoint_every` | 500 | Steps between checkpoints |
| `gguf_type` | `q8_0` | |

academia has no size limit of its own. The Tool's `memoryMiB` and `maxRunSeconds` are the limits:

- **Memory:** about 80 bytes per parameter (at batch 16 and windows of 512), plus 2 GiB.
- **Time:** on homelab's Arc, 8.4M parameters trained at about 7,300 tokens a second, so
  140M tokens took 5 h 18 min.
- **Checkpoint:** about 16 bytes per parameter, kept in the Tool's state (`stateMiB`, with
  `stateKey: [text]`). A run cut off by its time limit can be carried on: retry the node and it
  resumes.

### The vocabulary

The tokenizer is a byte-level BPE. On a narrow corpus it stops short of `--vocab`, and the model's
vocabulary is then the size the tokenizer reached. In example 13 it learned 1,440 of the 8,192
tokens asked. `academia.json` records both: `shape.vocab` (what the model has) and `vocabAsked`.

### What `academia.json` records

Beside the shape, the options and the loss (`first`, `last`), a pretrained model's
`academia.json` holds:

| Field | |
|---|---|
| `made` | `pretrain` (`base` is null) |
| `items` | The digests of the items it read |
| `vocabAsked` | `vocab`, against `shape.vocab`, the size reached |
| `separator` | The `separator` line, or null |
| `documents` | How many documents it read |
| `endOfText` | How many end-of-text marks are in the training text: one per document |
| `parameters` | The model's size, counting tied embeddings once |
| `precision` | `bfloat16` or `float32`, what it computed in (also in `train`'s `academia.json`) |
| `tokenizerFrom` | `items`, or `checkpoint` when a resumed run reused it |
| `resumedFrom`, `checkpointDiscarded` | The checkpoint it resumed from, or the first argument that differed and made it start over |

### A pretraining job

The Tool `pretrain` carries the GPU, the memory and the time (here `gpus: 1, gpuKind: arc, cpus:
8, memoryMiB: 32768, diskMiB: 20000`, `maxRunSeconds: 43200`, and `stateMiB` with `stateKey:
[text]` for the checkpoint). The node calls it:

```yaml
nodes:
  - name: pretrain
    executes: program
    program:
      image: academia:0.9.1
      command: [sh, -c, "cd /tmp && printf '%s' '{\"tokens\": 140000000, \"seq_len\": 2048, \"batch\": 8, \"separator\": \"---\", \"seed\": 13}' > args.json && drome-call --input text=repair-text --output weights pretrain args.json"]
    tools: [pretrain]
    inputs:
      - { dataset: repair-text }
    resources: { maxRunSeconds: 43500, maxWaitSeconds: 600 }
    output: { strength: executable, checks: [nonempty] }
```

Register it as you would a fine-tune, with an effect node that declares `registers`. A Model's
**first** version needs a `contextWindow` (the `seq_len`) and a `price` in the
`drome_register` call. A node of the same job can fine-tune the pretrained model by reading the
pretraining node's output as `train`'s `model`
([example 19](https://github.com/juanpons/drome/tree/main/test/examples/19-academia-tools) does). To train
on a **Dataset another node appends to**, use a second job: a job reads the Dataset version it
was admitted with, so it can't read what is added while it runs.

### Writing the corpus: `corpus` and `academia append`

The tool `corpus` writes training data from Job manifests you give it as `seeds` (each item one
valid manifest). The same seeds and `seed` always give the same bytes, and the file it wrote is
answered at `item`. It needs no GPU.

- `"kind": "text", "manifests": N`: N new manifests, each a variation of one seed (names, models,
  numbers, nodes added or dropped) that still validates, as one YAML stream: text for
  `pretrain`.
- `"kind": "repair", "examples": N`: N repair examples as JSON Lines, for `train`. Each breaks
  one line of a valid manifest, taking in turn a misspelt key, a wrong case, a quoted number, an
  unknown key and a wrong indent, and teaches the fix.

```yaml
- name: text
  executes: program
  program:
    image: academia:0.9.1
    command: [sh, -c, "cd /tmp && printf '%s' '{\"kind\": \"text\", \"manifests\": 20000, \"seed\": 13}' > args.json && drome-call --input seeds=my-manifests --output item corpus args.json"]
  tools: [corpus]
  inputs:
    - { dataset: my-manifests }
  resources: { maxRunSeconds: 2100, maxWaitSeconds: 600 }
  output: { strength: executable, checks: [nonempty] }
```

`academia append`, still a command, in an effect node that declares `appendsTo: <dataset>`,
adds each of its inputs to that Dataset as an item, by reference:

```yaml
- name: append-text
  executes: program
  touches: effect
  appendsTo: repair-text
  program: { image: academia:0.9.1, command: [academia, append] }
  inputs:
    - { from: corpus-text }
```

## The GPU probe

Before drome first runs an image on a GPU, it checks that the image can use that GPU. The check
runs once for each pair of **image** and **GPU**, and the result is remembered.

- **The GPU's facts.** At start, drome reads each GPU's driver, kernel, vendor and device, for
  example `i915`, `6.8.0-147-generic`, `0x8086:0x7d55`. They are shown in `GET /v0/hosts`
  (`client.hosts()`). A new driver or kernel makes a new pair, which is probed again.
- **The image's labels.** An image says how to probe it with labels in its configuration.
  academia's images set them when they are built:

  | Label | `academia:<version>` | `academia:<version>-cuda` |
  |---|---|---|
  | `org.drome.gpu.backend` | `xpu` | `cuda` |
  | `org.drome.gpu.userspace` | the Level Zero and compute-runtime versions | `cuda-runtime <version>` |
  | `org.drome.gpu.probe` | `["academia","probe"]`, the command to run | the same |

  An image without a probe label is never probed. Your own GPU images can set the same labels.
- **The backend check.** When the GPUs of the node's `gpuKind` each declare a `backend` and none
  is the image's `org.drome.gpu.backend`, admission rejects the job `gpu-backend-mismatch`, before
  any probe. A GPU or an image that names no backend skips this check, and the probe decides.
- **The probe.** Before the attempt's unit is created, drome runs the probe command in a unit
  of its own, given that one GPU, with no network, for at most 120 seconds
  (`drome serve --gpu-probe-seconds`). Exit 0 passes. `academia probe` checks that PyTorch sees
  a device of its backend (`xpu:0` or `cuda:0`) and that it multiplies two matrices as the CPU
  does.
- **Reported facts.** A probe can report what drome can't read itself: if the last line of its
  output is a JSON object with `facts`, drome keeps that object as the result's `reported`.
  `academia probe` reports the driver's version, and on CUDA the compute capability, for example
  `{"driver": "610.74", "capability": "7.5"}`.
- **A GPU with no facts.** Under WSL, drome reads no driver or kernel facts from the GPU, so a new
  driver wouldn't make a new pair. Such a GPU's result counts only until drome restarts, and the
  first job after a restart probes it again.
- **When it fails**, the attempt ends `capability`, with the reason
  `gpu-probe-failed: <image> on <kind> (<driver> <kernel> <vendor>:<device>): <why>`, and the
  node's unit never starts. Once every GPU of a kind has failed for an image, admission refuses
  a job that would run it there.
- **Reading the results:** `GET /v0/gpu-probes` (`client.gpu_probes()`), newest first, each with
  its pair, result, reason, time and the last 4 KiB of its output. A job's log records a
  `gpu-probe` record when one of its attempts waited for a probe.
- **Trying again:** once you have fixed the cause, the owner clears the result with
  `DELETE /v0/gpu-probes/<probe>` (`client.clear_gpu_probe(probe)`), and the pair's next use
  probes again.

On homelab's Arc, the first job running
academia 0.3.0 waited 2.7 seconds for its probe to pass; the second started with none.

### NVIDIA GPUs through CUDA

An NVIDIA GPU needs two things beside its device: the folder holding CUDA's driver library, which
is the host's and never in the image, and the backend `cuda`. Declare both in the
[host resources file](Installation#declaring-gpus):

```json
{
  "cpus": 6, "memoryMiB": 12288, "diskMiB": 60000,
  "gpus": [
    { "kind": "gtx1650", "devices": ["/dev/dxg"], "libraries": ["/usr/lib/wsl"], "backend": "cuda" }
  ]
}
```

drome binds each `libraries` folder read-only into every unit given that GPU: an attempt, a
Tool's unit, a Check's run and a probe. A Tool then names the CUDA image and the GPU's kind:

```yaml
kind: Tool
metadata: { name: pretrain, version: 1 }
spec:
  server:
    image: academia:0.9.1-cuda
    command: [academia, serve]
    stateMiB: 4096
    stateKey: [text]
  resources: { gpus: 1, gpuKind: gtx1650, cpus: 4, memoryMiB: 8192, diskMiB: 8000, maxWaitSeconds: 600 }
  maxRunSeconds: 7200
  calls:
    pretrain: { class: reads }
```

- **Under WSL 2**, as above, the GPU is `/dev/dxg` and the library folder `/usr/lib/wsl`. Two
  settings are yours, not drome's: a tmpfiles rule `z /dev/dxg 0660 root render -`, since drome
  refuses a device whose group is root's; and a Windows process kept attached to the distro from
  logon (for example a hidden `wsl -d Ubuntu --exec sleep infinity`), since WSL stops the distro,
  and drome with it, once nothing is attached.
- **On Linux with NVIDIA's own driver**, the devices are `/dev/nvidia*` and the library folder is
  the driver's. That setup hasn't been tried yet.
- **Turing cards** (GTX 16xx, RTX 20xx) have no native bfloat16, so academia computes in float32.

[Example 15](https://github.com/juanpons/drome/tree/main/test/examples/15-cuda-desktop) ran the whole path on a GTX 1650 under WSL.

## Troubleshooting academia

| What you see | What to do |
|---|---|
| `academia train` (or `pretrain`, `corpus`) exits 2 and names `academia serve` | From 0.8.0 these are tools. Declare the Tool and call it with `drome-call` ([above](#the-tools-of-academia-serve)) |
| A run's first status is `starting on cpu` and you meant a GPU | Started by drome: the Tool declares no `gpus`. At an endpoint: the image's backend found no GPU on that host, or the server was started with `--device cpu` |
| `no <backend> device sees the GPU given (<kind>)` | The image's backend can't see that GPU: run the image that matches it (`academia:<version>-cuda` for NVIDIA), and check its `libraries` |
| `gpu-backend-mismatch: ...` | The image's backend isn't the GPU's. Name the other academia image, or the right `gpuKind` |
| The job is rejected `model-has-no-weights` or `weights-not-stored` | The Model version names no weights, or a digest that was never imported. Import the packed tar and declare its digest |
| `model-input-on-agent` | Only program nodes read a Model's weights |
| A question naming a Dataset item | That example isn't valid, or is longer than `max_seq_len`. Fix the item, then respond `retry` |
| Out of space | Raise the Tool's `diskMiB`: about three times the model's size |
| A register attempt's log ends in `403 identity-ended` | Harmless: drome ended the attempt because the registration waits for the owner. The owner's answer starts the attempt that finishes it |
| `gpu-probe-failed: ...` | The image couldn't use that GPU: the reason ends with the probe's own. Read the result with `GET /v0/gpu-probes`, fix the cause, then the owner clears it to probe again |
| `pretrain` refuses a Model's weights | Give `pretrain` text items only |
| `pretrain` was given no text | Its inputs have no items |
| A question naming an item `not UTF-8` or `empty` | Fix the corpus, then respond `retry` |
| `pretrain` killed at its memory limit | Raise the Tool's `memoryMiB` (about 80 bytes per parameter plus 2 GiB), or give a large item a `separator` |
| A job with a Tool's `resources` is refused `no-resource-wait` | Give the Tool's `resources` a `maxWaitSeconds`, or the policy a `resourceWaitSeconds` |

## panorama

panorama is an Android app that lets programs reach the person holding the phone. Each program
the person lets in is a **connection** with a conversation of its own. To drome, panorama is a
tool at an endpoint, `mcp://<phone>:8770/mcp`, with two calls:

| Call | What it does | Class |
|---|---|---|
| `panorama.post` | Shows the person a text, a picture or both, and reads the text aloud | `acts`, risk class `message-person` |
| `panorama.messages` | Reads the conversation: the person's texts, what they said (as text recognised on the phone) and their photos. With `wait` it waits for the next entry | `reads` |

Only the person starts the camera or the microphone, and panorama calls no one: a job asks in a
post, then waits with `messages`.

This section covers panorama from drome's side. The app, its screens, its permissions and its
tools in full are in [panorama's own guide](https://github.com/juanpons/panorama/wiki/Home).

### What you need

- A phone on Android 13 or later with panorama installed and **Serving** switched on. See
  panorama's [Installation](https://github.com/juanpons/panorama/wiki/Installation).
- drome's host and the phone able to reach each other: the same Wi-Fi, or a VPN both are on.

### Install it as a Tool

1. **On the phone,** touch **Add connection** and give it a name, for example `drome`. panorama
   shows the connection's token, once.
2. **On drome's host,** keep the token as a secret, so that it is never in a file:

   ```bash
   drome secret set panorama-token --stdin      # paste the token
   ```

3. **Install the tool:**

   ```bash
   drome install mcp://<phone>:8770/mcp --credential panorama-token
   ```

   drome reads panorama's template and its skill from the phone itself and applies a `Tool` named
   `panorama`. Add `--outside` when the phone is someone else's: you then approve the Tool for
   each project. See [Installing a tool](Concepts-and-Manifests#installing-a-tool) for the other arguments.

Installing grants nothing by itself: a node reaches panorama only when it lists the Tool.

### Use it from a job

A node lists the Tool, and its task says what to ask:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: router-label, version: 1 }
spec:
  nodes:
    - name: ask
      executes: agent
      model: <your-model>
      tools: [panorama]
      task: >
        Ask the person on their phone for a photo of the router's label,
        wait for it, and report the model name printed on it.
  budget: { costCapUsd: 0.10, deadlineSeconds: 1800 }
```

Three things follow from what the calls are:

- **`post` acts on the world**, so it is recorded before it is made and goes through the
  approvals your policy and the node's `approval` set. See
  [Questions, requests and approvals](Concepts-and-Manifests#questions-requests-and-approvals).
- **The person answers when they choose.** Give the job a deadline long enough for a person, and
  expect the node to wait in `messages`.
- **Pictures travel as artifacts.** A photo the person sends becomes an artifact the node can
  read, and a node posts a picture by naming an artifact drome holds. drome carries the bytes
  both ways.

### Use it from your session

The Tool brings a skill, `panorama`, which drome serves with its own. Once your assistant has
drome's skills (say *"Install drome's skills"*), ask in plain words:

- *Ask me on my phone for a photo of the router's label, and tell me its model.*
- *When the job is done, tell me on my phone.*

The skill posts short texts, since they are read aloud, waits for your answers, and prints every
entry exchanged in the session, so that the session shows the conversation as the phone has it.

A photo you send arrives as an artifact. Your assistant reads it with drome's `artifact` by the
digest the answer names, and sees it as a picture.

A post your own assistant makes is made at once, with no approval asked: the session acts as
you. drome still records the call. Approvals apply to a node in a job, as
[Use it from a job](#use-it-from-a-job) says.

### What panorama cannot do

- Turn on the camera or the microphone, or call anyone: only the person does.
- Show one connection another connection's conversation.
- Take back a post. The person can erase an entry, but what was shown and read aloud was shown.
