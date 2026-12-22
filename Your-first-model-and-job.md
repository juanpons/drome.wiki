# Your first model and job

drome is [installed](Getting-started) and `drome build` answers. This page adds one model and
gets a first answer from it. It takes about ten minutes.

First you need a model server (section 1). Then there are two ways to do the rest, and they do
the same thing: ask your assistant (section 2), or type the commands on drome's host
(section 3). Pick one.

## 1. Have a model server

drome doesn't run models itself. It sends requests to a **model server**: any server that
speaks the OpenAI chat API. Pick one of the three.

**Ollama, on drome's host.** Install [Ollama](https://ollama.com), then fetch a small model:

```bash
ollama pull qwen3:4b
```

Ollama's address for drome is `http://127.0.0.1:11434/v1`.

**llama.cpp's `llama-server`, on drome's host.** Start it with a model file:

```bash
llama-server -m <your-model>.gguf --port 8080
```

Its address is `http://127.0.0.1:8080/v1`.

**A cloud provider**, such as Groq, OpenAI or OpenRouter. You need its address, for example
`https://api.groq.com/openai/v1`, and an API key.

> An address with `127.0.0.1` means **drome's host**, not your own computer. drome sends the
> requests, so the server must be reachable from the machine drome runs on.

## 2. Ask your assistant

Your assistant needs drome's skills: see [Install the skills](Getting-started#install-the-skills).

Then ask in plain words:

- *Add a model to drome.*

Or you can give more details:

- *Add the model my llama-server serves on port 8080 to drome.*

The skill `drome-add-model` then does the whole page for you, one question at a time:

1. **It asks** where the model is served, whether it needs a key, how large its context is, how
   many requests the server takes at once, and what to call the model.
2. **It shows you the Model's file** and applies it only when you say yes. drome answers
   `registered`.
3. **It offers a hello job**, a short test that asks the model to introduce itself. Say yes.
   This is your first job.
4. **It follows the job** until it ends, and shows you what the model wrote and what it cost.

If the model needs an API key, the assistant never sees it: it gives you one line to run
yourself, which hands the key straight to drome.

The assistant keeps both files in your project, under `drome/models/` and `drome/jobs/`. They
are the same files section 3 writes by hand.

## 3. Run by hand

Type these on drome's host.

### Add the model

A model is described in a small file, a **manifest**. Save this as `my-model.yaml`, with your
server's address and the model's name as the server knows it:

```yaml
apiVersion: drome/v0
kind: Model
metadata: { name: my-model, version: 1 }
spec:
  endpoint: http://127.0.0.1:11434/v1
  model: qwen3:4b
  contextWindow: 32768
  timeoutSeconds: 120
  price: { inputPerMTok: 0, outputPerMTok: 0 }
```

- `name` is what you will call the model in your jobs. Choose any name.
- `model` is the server's own name for it. `drome endpoint-models http://127.0.0.1:11434/v1`
  lists the names a server offers, under `models`, each as its `id`.
- `contextWindow` is how many tokens the model can read at once.
- `price` is in dollars per million tokens. Use 0 for a model you run yourself. drome uses it
  to keep each job under its budget.

Apply it:

```bash
drome apply my-model.yaml
```

drome answers `registered`.

**For a cloud provider**, three things are different. First store the key as a **Secret**.
drome keeps it, sends it only to that provider, and never shows it again, not to you and not to
any model:

```bash
printf %s "$GROQ_API_KEY" | drome secret set groq --stdin
```

Then name the secret in the manifest, and say that the model is outside:

```yaml
spec:
  endpoint: https://api.groq.com/openai/v1
  model: openai/gpt-oss-20b
  outside: true
  credential: groq
```

`outside: true` tells drome that someone else runs this model. What it writes is marked as
coming from outside, and drome uses the model only after you approve it:

```bash
drome apply my-model.yaml
drome approve Model my-model
```

### Run the hello job

A **job** is the work you give drome. This is the smallest one: one **node**, which is one
piece of work, done by one model. Save it as `hello.yaml`:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: hello, version: 1 }
spec:
  nodes:
    - name: hello
      executes: agent
      model: my-model
      task: Introduce yourself in two or three sentences.
  budget: { costCapUsd: 0.01, deadlineSeconds: 600 }
```

`budget` is required. This job may spend at most one cent and take at most ten minutes.
drome stops it if it would go over.

```bash
drome apply hello.yaml
```

drome answers `admitted`, with a **job id** that starts with `j`. Admitted means drome checked
the whole job before running any of it: the model exists, the budget is enough, nothing is
missing.

### Read the answer

Wait for the job to end. Use your own job id:

```bash
drome view <job> --show status --follow
```

If the job is still running, it prints a line each time the node changes, and stops when the
node's `state` is `success`. If the job has already ended, it prints one line, with `ended` as
`completed`. A hello job often ends before you have typed the command.

Then read the job's **result**:

```bash
drome view <job> --show result
```

Its `state` is `discharged`: the job did what it was asked, and its result passed its check.
Two fields hold the end result:

- `artifact` is the digest of what the model wrote. Read the text with it:

  ```bash
  drome artifact <digest>
  ```

- `receipt` is drome's record of how the result was made: which model answered, how many
  tokens it read and wrote, what it cost, and what checked it. Every result in drome has one.

To see everything that happened, in order:

```bash
drome view <job> --show log
```

It prints the job's records, each with its number, `seq`, and its `kind`, from `admitted` to
`discharged`.

---

## What drome did for you

Your job file was ten lines. drome filled in the rest and recorded each choice in the job's
log:

- **Instructions** for the model, around your task.
- **A check** on the output. With nothing else said, drome checks that the output is not
  empty. Later you will write checks that run tests or compare answers.
- **A result**: the node's output becomes the job's result.
- **An approver**: you, the owner, for anything that needs a person's yes.

## If it didn't work

| What you see | What it means |
|---|---|
| `apply` answers `refused`, with a reason | drome ran nothing. The reason names the field or the object that is wrong, such as a model name that doesn't exist. Fix the file and apply it again. |
| The job fails with `transient`, mentioning a connection | drome can't reach the model server. It retried by itself, then asked you how to go on. Check that the server runs, and that the address is right **from drome's host**. Then answer the question with `retry`. |
| The job fails naming tool calls or tool choice | The server doesn't support tool calls. Add `toolCalls: false` to the Model's `spec`, raise `version` to 2, and apply it again. |
| The job waits and nothing happens | The model may be loading. `drome view <job> --show status` shows what is running. A first answer from a large local model can take a minute or more. |
| A cloud provider's model is refused as not approved | Run `drome approve Model <name>`. |

More in [Troubleshooting](Troubleshooting).

## Next

- [Tutorials](Tutorials): ten worked examples, from this hello to training a model.
- [Skills](Skills): what to say to your assistant.
- [Concepts](Concepts-and-Manifests): what jobs, nodes, checks and labels are.
