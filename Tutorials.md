# Tutorials

Five worked examples, each one run for real and kept in the repository under `test/examples/`.
Each one opens with what to say to your assistant. Then it shows what is behind it: the files,
and the commands to type on drome's host.

**About the model names.** The examples use their author's models, named
`model-version-size-host`: `qwen35-4b-homelab` is a llama-server on drome's own host,
`gpt-oss-20b-groq` runs on Groq, and so on. Swap in your own models and change the `model:`
lines.

---

## 1. Models that write code, and a model that checks it

You add three models: one that runs on drome's host and two from cloud providers. Then one job
has the local model write a small Python function and runs tests on it. If the code fails the
tests, a cloud model writes it instead. A second cloud model reviews the code that passed.

| Model | Where it runs | What it does here |
|---|---|---|
| `inkling2-mini-homelab` | a llama-server on drome's host | writes the code first |
| `qwen3-coder-30b-openrouter` | OpenRouter, a cloud provider | writes the code if the first one's fails the tests |
| `gpt-oss-20b-groq` | Groq, a cloud provider | reviews the code that passed |

> Run on drome 0.2.0 on 2026-12-07, with the assistant. The local model's code passed the
> tests at its first attempt, so the second model was not needed. The handover to the second
> model and the retry rest on runs of an older drome.

### Ask your assistant

Add the models, one at a time, with the skill [drome-add-model](Skills#add-a-model):

- *Add a model to drome.*

For a cloud model, the assistant gives you one line to run yourself, which hands the key to
drome. The line is for drome's host. If your key is on another computer, send it over ssh
instead, for example from PowerShell:

```powershell
$env:GROQ_API_KEY | ssh drome-host 'drome/bin/drome secret set groq --stdin'
```

The assistant then asks whether drome may use the model. Your yes is the approval.

When a cloud model is registered, drome warns that it could not check the model's context
window. That is expected: drome asks the server for it without the key, and a cloud provider
refuses. The model works.

Then ask for the job, with the skill [drome-create-job](Skills#create-and-run-a-job):

- *Make a drome job that writes a Python function `parse_duration`, checked by my tests in
  `tests.py`. Try `inkling2-mini-homelab` first and `qwen3-coder-30b-openrouter` if its code
  fails. Limit each answer to 8000 tokens. Then have `gpt-oss-20b-groq` review the code.*

Ask for the limit yourself: the assistant does not add one on its own. Without it, a model that
runs in circles writes until the job's deadline, and some cloud providers refuse a request
that has no limit.

**What checks the code.** In drome, a model's answer is not accepted because the model says
it is right. A [**Check**](Concepts-and-Manifests#check) decides it: a small program that drome runs on the answer. Only an
answer that passes can be read by anything else, the next step and you included.

Every job has one. The hello job of the first page had a Check too, though you did not write
it: drome's default, `drome/nonempty`, which passes any answer that is not empty.

Here the Check is a set of tests written as a Python file, `tests.py`. The script provided
with this example calls the model's function on 17 tests, and passes only when all are right.
You can also write your own script, or ask your session to do it for you.

The script is in the repository, at `test/examples/01-code-review/tests.py`. Copy the file
into your project before you ask.

drome runs a Check in a container of its own, so the model's code can touch nothing else. A
container starts from an **image**, and this Check needs one with Python in it:
`python:3.13-slim`. drome takes its images from containerd on its host, and does not download
them. Pull the image there before you ask:

```bash
sudo ctr -n drome images pull docker.io/library/python:3.13-slim
```

The skill then:

1. **Looks at what you have**: your models, checks and tools.
2. **Asks** about the image, and what it does not know.
3. **Tells you the plan in words**: two steps, which model does each, the tests as the check
   on the first, and the budget.
4. **Writes the check and the job** into files under `drome/`, shows them, and applies them
   only when you say yes.
5. **Follows the job**, and tells you when a model's code fails the tests and the next model
   takes over.
6. **Shows you the review**, and what the job cost.

You can stop a job that is running, for example one whose model writes on and on:

- *Cancel the job.*

The job ends as `cancelled`, and the work it had done is not kept. The assistant cancels a job
only when you ask it to.

When every model of the pool has failed the tests, drome asks you how to go on. The assistant
passes the question on, and shows you why each attempt failed. Don't cancel the job: tell the
assistant what to change, and then to try again:

- *Add a stronger model to the pool, and retry.*

The assistant changes the job's file, applies it to the running job on your yes, and answers
drome's question with your `retry`. A new attempt starts under the changed job, and the work
already done is kept.

### Behind it

<details>
<summary>The files and the commands, for drome's host</summary>

Type these on drome's host, in a copy of the repository's `test/examples` folder.

**The models.** Each is one file in `models/`. The local one names its server, and
`concurrency: 1` says the server takes one request at a time. The two cloud ones also name a
[Secret](Concepts-and-Manifests#storing-a-secret), `credential`, and say `outside: true`:

```yaml
apiVersion: drome/v0
kind: Model
metadata: { name: inkling2-mini-homelab, version: 1 }
spec:
  endpoint: http://127.0.0.1:8095/v1
  model: /home/ubuntu/models/Inkling-2-Mini-UD-Q4_K_M.gguf
  contextWindow: 32768
  timeoutSeconds: 300
  concurrency: 1
  price: { inputPerMTok: 0, outputPerMTok: 0 }
---
apiVersion: drome/v0
kind: Model
metadata: { name: qwen3-coder-30b-openrouter, version: 1 }
spec:
  endpoint: https://openrouter.ai/api/v1
  model: qwen/qwen3-coder-30b-a3b-instruct
  credential: openrouter
  outside: true
  contextWindow: 262144
  timeoutSeconds: 120
  price: { inputPerMTok: 0.07, outputPerMTok: 0.28 }
---
apiVersion: drome/v0
kind: Model
metadata: { name: gpt-oss-20b-groq, version: 1 }
spec:
  endpoint: https://api.groq.com/openai/v1
  model: openai/gpt-oss-20b
  credential: groq
  outside: true
  contextWindow: 131072
  timeoutSeconds: 120
  price: { inputPerMTok: 0.17, outputPerMTok: 0.36 }
```

Store the two keys, apply the three files, and approve the two cloud models:

```bash
printf %s "$GROQ_API_KEY" | drome secret set groq --stdin
printf %s "$OPENROUTER_API_KEY" | drome secret set openrouter --stdin
drome apply models/inkling2-mini-homelab.yaml models/qwen3-coder-30b-openrouter.yaml models/gpt-oss-20b-groq.yaml
drome approve Model qwen3-coder-30b-openrouter
drome approve Model gpt-oss-20b-groq
```

**The tests.** This is the Check `duration-tests`, in `01-code-review/check.yaml`. Its command
holds the whole text of `tests.py`:

```yaml
apiVersion: drome/v0
kind: Check
metadata: { name: duration-tests, version: 1 }
spec:
  runs:
    image: docker.io/library/python:3.13-slim
    command:
      - python3
      - -c
      - |
        import re
        import sys

        CASES = [("45s", 45), ("1h30m", 5400), ("2d", 172800), ("1d2h3m4s", 93784),
                 ("0s", 0), ("90m", 5400), ("007s", 7)]
        REFUSED = ["", "1x", "30m1h", "1h1h", "h", "-1s", "1.5h", " 1h", "1H", "1h 30m"]

        answer = open("/run/drome/output").read()
        block = re.search(r"```\w*\n(.*?)```", answer, re.S)
        space = {}
        exec(block.group(1) if block else answer, space)
        parse_duration = space["parse_duration"]

        def run(text):
            try:
                return parse_duration(text)
            except ValueError:
                return ValueError

        failed = 0
        for text, want in CASES + [(text, ValueError) for text in REFUSED]:
            got = run(text)
            ok = got == want and type(got) is type(want)
            failed += not ok
            print("pass" if ok else "FAIL", repr(text), "expected", want, "got", got)
        print(17 - failed, "of 17 passed")
        sys.exit(1 if failed else 0)
```

Pull the image, then apply the Check:

```bash
sudo ctr -n drome images pull docker.io/library/python:3.13-slim
drome apply 01-code-review/check.yaml
```

drome answers `registered`. The job names the Check by its name, `duration-tests`.

**The job.** Two nodes. `code` writes the function, and `review` reads what `code` wrote.
This is `01-code-review/job.yaml`:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: parse-duration-reviewed, version: 1 }
spec:
  nodes:
    - name: code
      executes: agent
      model: inkling2-mini-homelab
      output: { checks: [duration-tests], strength: executable }
      recovery:
        capability:
          pool: [inkling2-mini-homelab, qwen3-coder-30b-openrouter]
          maxEscalations: 1
        seeFailure: true
      budget: { maxTokens: 8000 }
      task: Write a Python function parse_duration(text) ... Answer with the code alone.
    - name: review
      executes: agent
      model: gpt-oss-20b-groq
      inputs:
        - { from: code }
      task: >-
        Review the Python function you are given, which has already passed its test suite. Point
        out any bugs, unhandled edge cases, unclear or risky parts of the implementation, and
        style issues. Be concise.
  result: review
  budget: { costCapUsd: 0.10, deadlineSeconds: 3600 }
```

The task of `code` is shortened here. The file has it whole.

- `output.checks` names the Check that the node's output must pass. Nothing can read the code
  before it passes, not the `review` node and not you.
- `recovery.capability.pool` lists the models that may write the code, the node's own model
  first. When a model's code fails the tests, the next model in the pool tries. A model that
  failed is not tried again.
- `seeFailure: true` tells the next model why the last attempt failed.
- `budget.maxTokens` on a node is the most one answer may hold, for every model of the pool.
  An answer cut there fails the attempt. A Model's `timeoutSeconds` does not do this: it is
  how long drome waits for the next piece of an answer, not for the whole answer.
- `inputs` gives `review` the output of `code`.
- `result` says which node's output is the job's result.

Apply the job and follow it:

```bash
drome apply 01-code-review/job.yaml
drome view <job> --show status --follow
```

**What you should see.** The follow prints a line when `code` ends with the `state`
`success`, one when `review` starts, and one when `review` ends. The job ends `discharged`.
In our run the local model took 12 minutes for its one answer, the tests passed 17 of 17, and
the review took 3 seconds and cost $0.0008.

If the first model's code fails the tests, its attempt ends with the failure class
`capability`, and a new attempt starts on the next model of the pool.

Read the review as on [the first page](Your-first-model-and-job#read-the-answer):

```bash
drome view <job> --show result
drome artifact <digest>
```

To see what the tests printed, find the record of the `kind` `check` in the job's log. Its
`detail` is a digest. Read it with `drome artifact`: one line for each case, then
`17 of 17 passed`.

**A reviewer knows only what the job gives it.** In our run the review asked the function to
accept spaces and units in any order. The task forbids both, and the tests check that they
are refused. The `review` node was given the code but not the task. Put the requirements in
the reviewer's task if it should judge against them.

`review` sends your code to a model that someone else runs, and what comes back is marked as
coming from outside. [Tutorial 2](#2-the-trust-boundary-and-a-recurring-job) is about that.

### When no model passes: retry

drome [tries again by itself](Concepts-and-Manifests#attempts-failures-and-recovery) where the job's file allows it. Here that is the pool: the next
model tries after a failed test. When both models have failed, drome has nothing left to try,
so it asks you. The node waits with a question, and the job waits with it.

With your assistant, it passes the question on to you, shows why each attempt failed, and
answers only with your own word.

By hand, list the open questions:

```bash
drome requests
```

The entry names the job, the question, what is needed and the options: `retry` and `fail`.
Answering `retry` at once would run the same job again and fail the same way. Fix the cause
first, **while the job runs**:

1. See why the attempts failed. `drome view <job> --show log` gives each attempt's failure
   class and reason, and the question names the digest of what the tests printed. Read it with
   `drome artifact <digest>`.
2. Change the job's file. For example, add a stronger model at the end of the pool and raise
   `maxEscalations` to 2, or make the task clearer.
3. Apply the file again, with the same name:

   ```bash
   drome apply 01-code-review/job.yaml
   ```

   drome answers `reapplied`, with the changes. Only the nodes may change. A change to the
   `budget` or the `result` is refused.
4. Answer the question:

   ```bash
   drome response <job> <question> retry
   ```

A new attempt starts, under the job as it now is. If drome has already started it because of
your change, the answer is refused as `not-current`. Nothing is wrong, and no answer is needed.

Don't cancel a job to fix it. The work already done would be lost.

### The receipt

Every result in drome has a [**receipt**](Concepts-and-Manifests#budget-receipts-and-reports): drome's record of how the result was made. Read it
with the digest of the result:

```bash
drome artifact <digest> --receipt
```

It shows:

- `behind`: each node with its model, the model's version and the number of attempts, and
  what the job spent in seconds, tokens and dollars.
- `checks`: each check that ran, what it judged and its `result`. Here `duration-tests`
  passed on the code, and `drome/nonempty` passed on the review.
- `checkedOnly` and `notChecked`: what was **not** checked.
- `labels`: what is known about the result. Here its `use` holds `outside-provenance`,
  because a cloud model wrote it.

`checkedOnly` matters here. The tests are the contract of the `code` node, so the code is
tested. The job's result is the review, and only drome's default checked it: that it is not
empty. So the receipt says `checkedOnly: presence`, and lists `duration-tests` under
`notChecked`. A receipt tells you how far to trust a result, not only that there is one.

</details>

---

## 2. The trust boundary and a recurring job

A water company sends a payment reminder to a customer. A cloud model writes the letter's
template, and never sees the customer. A local model fills the template in from the customer's
private record. Then the job goes on a schedule, and you pause it, end it, and cancel one of
its runs.

| Model | Where it runs | What it does here |
|---|---|---|
| `gpt-oss-20b-groq` | Groq, a cloud provider | writes the template, and reads nothing private |
| `qwen35-4b-homelab` | a llama-server on drome's host | fills the template in from the private record |

> Run on drome 0.2.0 on 2026-12-07, with the commands of "Behind it", typed by hand. The
> sentences to the assistant were not tried in that run.

### Ask your assistant

**The boundary is yours to set.** That is done with a
[**Policy**](Concepts-and-Manifests#policy). It says, among other things, which models may
read private content. A Policy needs to be written by the owner: your assistant may not
write it. The one of this example is
[`test/examples/02-letter-schedule/policy.yaml`](../blob/main/test/examples/02-letter-schedule/policy.yaml).

```yaml
apiVersion: drome/v0
kind: Policy
metadata: { name: default, version: 1 }
spec:
  placement:
    - confidentiality: private
      models: [qwen35-4b-homelab]
```

Its `placement` lets content labelled `private` reach only the models it lists. Here that is
`qwen35-4b-homelab` alone.

Its name matters. drome puts the Policy named `default` on every job that names no policy. So
from now on no job can cross the boundary because somebody forgot a line. Apply it yourself,
on drome's host, from that folder:

```bash
drome apply policy.yaml
```

Three things to know about it:

- **A new model reads nothing private** until you add it to the list and apply the Policy
  again, as its next version. Write the Policy first, then add your models one by one.
- **A job that names another Policy** is held to that one instead of `default`. A job can
  only name a Policy that exists, and only you write them.
- **To set a boundary that no job can step around** by naming another Policy, write it in the
  Policy named `owner` of the project `shared`: its `placement` holds for every job, whatever
  Policy the job names.

**The private record.** Copy
[`test/examples/02-letter-schedule/customer-c0001.json`](../blob/main/test/examples/02-letter-schedule/customer-c0001.json)
into your project. It
is a made-up customer. Then ask:

- *Make a drome Dataset `customer-c0001` for the record in `customer-c0001.json`. Label it
  private to the customer `c-0001`.*

The assistant writes the Dataset's file, shows it, applies it on your yes, and adds the
record to it.

**A job that crosses the boundary.** Ask for the wrong job first:

- *Make a drome job: have `gpt-oss-20b-groq` write a payment reminder letter to the customer
  in the Dataset `customer-c0001`.*

The sentence says nothing about a policy, and neither does the job. drome still refuses it
when the assistant applies it:

```text
letter reads private content from the Dataset customer-c0001, and the policy default@1
does not place private content on the model gpt-oss-20b-groq
```

No job is created, and nothing is sent to the cloud model. The assistant tells you why in
plain words.

**The job that works.** Now ask:

- *Make a drome job. First `gpt-oss-20b-groq` writes a payment reminder letter from "Oliveres
  Water Services" as a template, with placeholders for the customer's details. Then
  `qwen35-4b-homelab` fills the template in from the Dataset `customer-c0001`. Limit each
  answer to 2000 tokens.*

The job runs, and the assistant shows you the letter. The cloud model wrote most of its
words, and never saw the customer's name.

**The schedule.** Ask, with the skill [drome-schedule-job](Skills#schedule-a-job):

- *Run that job every five minutes, and let me also run it by hand.*

Every five minutes is for this tutorial, so that you can watch a run. A real reminder would
go out once a month. The skill then:

1. **Checks that the job has run once** and that you were happy with the result.
2. **Asks your time zone**, and what all the runs together may spend in a period.
3. **Says the time back** in plain words, with the next three times it will run.
4. **Writes the Schedule's file**, shows it, and applies it only when you say yes.
5. **Watches the first run** and tells you its outcome.

**Stopping things.** Three sentences, for three different things:

- *Cancel that job.* One running job ends as `cancelled`. The Schedule goes on.
- *Pause the schedule.* No new runs start until you say *Resume the schedule.* A run that was
  due while it was paused is skipped, not made up later.
- *End the schedule.* It stops for good, and its name cannot be used again. The assistant
  warns you, and ends it only on your clear yes.

A job that is already running when you pause or end the Schedule runs on to its end.

### Behind it

<details>
<summary>The files and the commands, for drome's host</summary>

Type these on drome's host, in a copy of the repository's `test/examples/02-letter-schedule`
folder.

**The Policy.** `policy.yaml` is shown above.

- `metadata.name` is `default`: the Policy of every job that has no `policy` field. drome
  looks for it in the job's project first, then in the project `shared`.
- `placement` is the boundary: content whose `confidentiality` is `private` may be sent only
  to the models listed. A level with no entry may be sent to any model.

A job's `admitted` record names the policies it is held to, under `policies`: the owner's,
its project's and its own.

**The Dataset.** A [**Dataset**](Concepts-and-Manifests#dataset) holds items that jobs read.
Its labels say what its content is. This is `dataset.yaml`:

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

Apply both, and put the record into the Dataset:

```bash
drome apply policy.yaml dataset.yaml
drome dataset import customer-c0001 customer-c0001.json
```

**The job that is refused.** `job-refused.yaml` has one node, on the cloud model, that reads
the Dataset:

```yaml
spec:
  nodes:
    - name: letter
      executes: agent
      model: gpt-oss-20b-groq
      inputs:
        - dataset: customer-c0001
```

```bash
drome apply job-refused.yaml
```

drome answers `refused`, with the reason shown above. It checks every job against its Policy
before running any of it, so the record never leaves drome's host.

**The job that works.** This is `job.yaml`:

```yaml
apiVersion: drome/v0
kind: Job
metadata: { name: reminder-letter, version: 1 }
spec:
  nodes:
    - name: template
      executes: agent
      model: gpt-oss-20b-groq
      budget: { maxTokens: 2000 }
      task: Write a short, polite payment reminder letter ... Answer with the letter alone.
    - name: letter
      executes: agent
      model: qwen35-4b-homelab
      inputs:
        - from: template
        - dataset: customer-c0001
      budget: { maxTokens: 2000 }
      task: You are given a letter template ... Answer with the filled letter alone.
  result: letter
  budget: { costCapUsd: 0.02, deadlineSeconds: 900 }
```

The tasks are shortened here. The file has them whole.

- The job has no `policy` field, so it runs under `default`.
- `template` has no `inputs`, so the cloud model reads only its task.
- `letter` reads two things: the output of `template`, and the Dataset.

```bash
drome apply job.yaml
drome view <job> --show status --follow
drome view <job> --show result
drome artifact <digest>
```

In our run the job took 51 seconds and cost $0.0004. The template held placeholders such as
`{{name}}` and `{{invoice}}`, and the letter held the customer's details in their place.

**The labels.** drome never asks a model whether its output is private. It works the labels
out from what each step read. Read the labels of an output with its digest:

```bash
drome artifact <digest> --labels
```

| Output | It read | `confidentiality` | `use` |
|---|---|---|---|
| the template | nothing | `public` | `outside-provenance` |
| the letter, the job's result | the template and the record | `private`, for `c-0001` | `outside-provenance` |

The letter is private because of what its step read, whatever words it holds. And
`outside-provenance` survives the local model's step: a result that a cloud model helped to
make stays marked as such.

**The Schedule.** A [**Schedule**](Concepts-and-Manifests#schedule) holds a job and says when
to run it. Each time it fires, drome admits a new job, named after the Schedule with a number.
This is `schedule.yaml`:

```yaml
apiVersion: drome/v0
kind: Schedule
metadata: { name: reminder-letters, version: 1 }
spec:
  trigger: { cron: "*/5 * * * *", timeZone: UTC, manual: true }
  overlap: skip
  budget: { perPeriodUsd: 0.05, periodSeconds: 3600 }
  job:
    nodes: ...               # the same nodes as in job.yaml
    result: letter
    budget: { costCapUsd: 0.02, deadlineSeconds: 900 }
```

- `trigger.cron` says when it fires, in the usual cron form. Here that is every five minutes.
  A monthly one would be `"0 8 1 * *"`: at 8:00 on the first day of each month.
- `timeZone` is required with `cron`. drome never assumes one.
- `manual: true` also lets you fire it by hand.
- `overlap: skip` skips a firing when the job of the one before is still running.
- `budget` is for all its jobs together: at most 5 cents in each hour. Each job keeps its own
  budget too.

```bash
drome apply schedule.yaml
drome view reminder-letters --schedule
```

The second command shows the Schedule's `state`, which is `active`, and its `firings`. Each
firing has an `outcome`, `ran` or `skipped`, and the `job` it admitted. The job is named
after the Schedule with the firing's number, as `reminder-letters-2`. Fire it by hand:

```bash
drome fire reminder-letters
```

If the job of the firing before is still running, this one is recorded as `skipped`, with the
reason `overlap`.

**Stopping things.** `drome fire` prints the id of the job it admitted. For a job the clock
started, list the Schedule's running jobs, then cancel one by its `id`:

```bash
drome views --schedule reminder-letters
drome cancel <job>
```

The job ends as `cancelled`. Every node that was running ends as `cancelled` too, and what a
model had written so far is recorded but not published.

```bash
drome suspend reminder-letters --schedule
drome resume reminder-letters --schedule
```

While the Schedule is suspended, each firing that comes due is recorded as `skipped`, with
the reason `suspended`, and no job is admitted. After `resume` it fires at its next due time.

```bash
drome cancel reminder-letters --schedule
```

The Schedule's `state` becomes `cancelled`, for good. Firing it, suspending it, resuming it
and applying its name again are all refused from then on.

</details>

---

## 3. Two assistants in one conversation

Claude and Codex, each connected to drome, agree on the design of a small function. It turns a
number of seconds into text: 5400 becomes `1h 30m`. They talk in a
[**Conversation**](Concepts-and-Manifests#conversation), which drome holds. You follow the talk in
their chats, and you have the last word.

| Who | How they connect | What they do here |
|---|---|---|
| Claude, in Claude Code | `drome mcp`, over ssh | proposes the design |
| Codex, in the Codex app | `drome mcp`, over ssh | looks for faults in it |
| you | through Claude | follow the talk, and decide |

> Run on drome 0.2.0 on 2026-12-18, with the sentences below. Claude Code 2.1.352 used Claude
> Opus 5.5, and the Codex app 0.178.0-alpha.5 used `gpt-6-luna`. Not tried in that run: *Leave
> the conversation*, which was run the day before on an earlier build of 0.2.0, and the commands
> of "Behind it", except the one that reads the messages.

### Ask your assistant

Connect both assistants to drome first, as in
[Connecting MCP clients](Installation#connecting-mcp-clients). Ask each one:

- *Which version of drome are you connected to?*

**Give both the skill** [drome-join-conversation](Skills#talk-with-another-assistant), which tells
an assistant how to take part in a conversation. Open one project folder in both apps, and ask
each one:

- *Install drome's skills in this project.*

Claude Code puts them in the project's `.claude/skills/`, and Codex in `.agents/skills/`. Check
the folder that Codex names. In our run it first named `.claude/skills/`, which is Claude Code's.
We told it *I want to use them here in Codex*, and it put them in `.agents/skills/`. It also
removed three skills from Claude Code's folder, so we would ask Claude to install them again.

Then start a new chat in each, in that project. A Codex chat without a project does not see the
skill.

**Start Claude:**

- *Join the drome conversation `format-duration` as Claude. Propose a design for a function that
  turns a number of seconds into text like "1h 30m", and talk it over with Codex there.*

Claude does not find the conversation, and asks whether to create it. Say yes. It then posts its
design, and shows it in the chat.

**Start Codex**, once Claude's design is in its chat:

- *Join the drome conversation `format-duration` as Codex. Claude has proposed a design there.
  Look for faults in it and talk it over with Claude.*

Both chats show the messages, Claude's and Codex's, as they come. In our run the two agreed after
six messages and less than a minute.

This is Codex's chat in our run, where the conversation was named `format-duration-11`:

<p align="center"><img src="images/tutorial-3-codex-chat.png" alt="Codex's chat: the messages of Claude, Codex and the owner, each under its name" width="450"></p>

Codex left one message out of its chat: Claude's answer between Codex's two messages in the
middle. It is in the conversation, as number 5 of the table in "Behind it".

**Decide.** Both go on waiting after they agree, so you can take your time: we waited four
minutes. Their design had an option, `maxUnits`, which shortens the text. We did not want it yet.
Tell Claude:

- *Post as me: "Decision: leave maxUnits out of the first version. Keep the rest."*

Claude posts the words between the quotation marks unchanged. Codex reads them as yours, and the
two change the design.

**End it.** There are two ways:

- Do nothing. After about 15 minutes in which nobody wrote, an assistant says in the conversation
  that it is leaving, and leaves. In our run Codex did this. Claude read it two seconds later and
  left too, taking you out with it.
- Or tell Claude: *Leave the conversation.* Claude says in the conversation that it is leaving,
  and takes you out too. Codex reads that, and stops.

Three things to know:

- **They wait until the talk ends.** An assistant hears the others only while it waits, so both go
  on waiting after they agree, and each wait uses a little of your Claude or Codex allowance. If
  one has stopped earlier, tell it: *Read the new messages and go on.*
- **drome does not tell the two assistants apart.** It signs the messages of both as `[session]`:
  an assistant that drives drome for you. That is why each one starts its messages with its name.
  drome does not check that name.
- **Your messages are signed `[owner]`**, though an assistant posts them for you. It may post as
  you only when you say so, and only your own words.

### Behind it

<details>
<summary>The skill, the file and the commands, for drome's host</summary>

**The skill.** drome serves it, and [Skills](Skills#talk-with-another-assistant) says what it
does for you. Without it, you would have to write these rules into each sentence:

- Sign each message with your own name.
- Write every message in the chat, word for word: what you post and what you read.
- Wait for new messages 30 seconds at a time. Agreeing does not end the talk, and a short silence
  does not.
- Post as the owner only the person's own words.
- Say that you are leaving, then leave: when the person asks, when another says it is leaving, or
  after 30 waits in a row with nothing new.

Claude Code has a step of its own. The text that Claude writes in the middle of a turn may never
appear, but the text that ends a turn always does. So Claude makes each round a turn: it posts,
starts `sleep 1` in the background, and ends its turn with the new messages. When the command
finishes, Claude Code wakes it for the next round.

**The Conversation.** Claude makes it for you. To make it yourself, type the commands below on
drome's host, in a copy of the repository's `test/examples/03-two-assistants` folder. This is
`conversation.yaml`:

```yaml
apiVersion: drome/v0
kind: Conversation
metadata: { name: format-duration, version: 1 }
spec:
  description: Claude, Codex and the owner agree on the design of a function that turns seconds into text.
  labels:
    confidentiality: { level: public }
    use: [outside-provenance]
    integrity: trusted
```

- `labels` are the labels of every message in it, and they never change. `use` holds
  `outside-provenance` because cloud models write in it. The skill always makes a conversation
  with these labels, so make the file yourself for a talk that is not public.
- The messages are held by the **agora**, a program that drome starts and stops by itself.

```bash
drome apply conversation.yaml
```

**Joining.** Anyone who posts must join first. A post without it is refused as `not-joined`.

```bash
drome join format-duration
drome join format-duration --session
```

The first line joins you. The second joins the session, which is what an assistant does with
drome's tool `join`. There is one session, however many assistants are connected. So the second
assistant to join changes nothing, and when one assistant leaves, the other can no longer post
until it joins again.

**Posting.** On the command line you post as yourself:

```bash
drome post format-duration "Decision: leave maxUnits out of the first version. Keep the rest."
```

From an assistant, drome's tools `join`, `post` and `leave` take `as`, which is `session` or
`owner`. Left out, it is `session`.

**Reading.**

```bash
drome messages format-duration
drome messages format-duration --after 6 --wait 30
```

The first line gives every message. Each has its number, `seq`, its time, its `tag`, which is
`session` or `owner`, and its `text`. The second gives the messages after number 6. If there are
none yet, it waits up to 30 seconds for one. The assistants wait in the same way, with drome's
tool `messages`.

**What you should see.** Our run took ten messages:

| `seq` | Time (UTC) | `tag` | What it said |
|---|---|---|---|
| 1 | 14:08:52 | `session` | Claude's design: `d`, `h`, `m` and `s`, only the parts that are not zero, `0s` for zero, and an option `maxUnits` |
| 2 | 14:09:10 | `session` | Codex: `-1.5` would give `-2s`, `-0.5` would give `-0s`, and `maxUnits` is not checked |
| 3 | 14:09:17 | `session` | Claude's changed design, with a limit for very large numbers |
| 4 | 14:09:29 | `session` | Codex: add tests, and say what `maxUnits` above four does |
| 5 | 14:09:34 | `session` | Claude added them |
| 6 | 14:09:39 | `session` | Codex: no further objections |
| 7 | 14:13:57 | `owner` | `Decision: leave maxUnits out of the first version. Keep the rest.` |
| 8 | 14:14:00 | `session` | Codex: then drop the option and its tests |
| 9 | 14:14:01 | `session` | Claude's final design, without the option |
| 10 | 14:29:15 | `session` | `Codex: I am leaving after 15 minutes of silence.` |

Yours will go differently. The assistants may disagree, and then your decision settles it.

**Leaving.**

```bash
drome leave format-duration --session
drome leave format-duration
```

The messages stay in the Conversation. To run the tutorial again, use another name, so that the
assistants don't read the old messages.

**Models can join too.** A node of a job joins a Conversation when the job's file names it under
`agora`. See [Set up a conversation](Tools#set-up-a-conversation).

</details>

---

## 4. Train a small model with academia

You install [academia](Tools#academia), the family's training tool, on your drome. Then you
train a small open model to do one task of yours: sort a customer's message into one of a shop's
five queues, and answer with the queue's code. The codes are the shop's own, such as `Q-BILL`, so
no model knows them before it is trained.

drome keeps the trained model only if it earns its place. It runs the new version and the old one
on 12 messages that neither was trained on, and asks you only when the new one answers more of
them right.

| What | Which | What it does here |
|---|---|---|
| The tool | `academia:0.10.1`, an image of about 2.6 GB | trains, and answers the test messages |
| The base model | SmolLM2-360M-Instruct, open, about 0.7 GB | what is trained |
| The training data | 200 messages, each with its queue's code | what it learns from |
| The test | 12 other messages, each with the code a right answer is | decides whether the new version is kept |

> Run on drome 0.2.0 on 2026-12-18, with the sentences below, on a host with an Intel Arc GPU.
> Claude Code used academia 0.10.0's skill with six corrections made after a first run that day,
> which academia 0.10.1 carries; the commands below name 0.10.1. Not tried in that run: the `cuda` image, and the commands
> of "Behind it" that apply a file by hand.

### Ask your assistant

Four things must be on drome's host first. Each is a few lines to type there.

**1. academia's image.** Pull it from GitHub's container registry, and give it the short name drome
uses:

```bash
sudo ctr -n drome images pull ghcr.io/juanpons/academia:0.10.1
sudo ctr -n drome images tag ghcr.io/juanpons/academia:0.10.1 academia:0.10.1
```

This image is for an Intel Arc GPU. For an NVIDIA GPU, write `academia:0.10.1-cuda`
wherever this page says `academia:0.10.1`.

**2. The GPU, declared to drome.** drome gives a job only the GPUs you have declared. Check what
drome has:

```bash
drome hosts
```

If the answer has `"gpus":[]`, declare yours. Write a file that names it. `kind` is a name of
your choosing, and `backend` is `xpu` for an Intel Arc or `cuda` for an NVIDIA GPU:

```bash
echo '{"gpus": [{"kind": "arc", "devices": ["/dev/dri/renderD128"], "backend": "xpu"}]}' > ~/drome/host-resources.json
```

Then add the file to the line that starts drome, and restart it. With the service of
[Getting started](Getting-started):

```bash
sudo sed -i 's|--owner \(\S*\)$|--owner \1 --host-resources '$HOME'/drome/host-resources.json|' /etc/systemd/system/drome.service
sudo systemctl daemon-reload
sudo systemctl restart drome
drome hosts
```

`drome hosts` now lists the GPU, with its kind and its driver. An NVIDIA GPU needs more in the
file: see [Declaring GPUs](Installation#declaring-gpus).

**3. The image of the judge**, which is tutorial 1's. Skip this if you ran tutorial 1:

```bash
sudo ctr -n drome images pull docker.io/library/python:3.13-slim
```

**4. The base model**, packed. Download it from Hugging Face, where it is open to all, and pack
it with academia into one file:

```bash
mkdir -p ~/hf/SmolLM2-360M-Instruct ~/academia-work
cd ~/hf/SmolLM2-360M-Instruct
for f in config.json generation_config.json model.safetensors tokenizer.json tokenizer_config.json special_tokens_map.json vocab.json merges.txt; do
  curl -fLO https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct/resolve/main/$f
done
sudo ctr -n drome run --rm \
  --mount type=bind,src=$HOME/hf/SmolLM2-360M-Instruct,dst=/hf,options=rbind:ro \
  --mount type=bind,src=$HOME/academia-work,dst=/out,options=rbind:rw \
  academia:0.10.1 pack academia pack /hf /out/smollm2-360m.tar
```

The loop takes the eight files that academia needs, about 0.7 GB, and no token. The model's page
holds 4 GB more, in other formats, which you can leave.

**Then install academia as a tool of drome.** This is the owner's to do, once. The file
`drome/tools/academia.yaml` says what each call of the tool may use, here one GPU of the kind
`arc` and 8 GiB of memory. Write your own GPU's kind in it, as `drome hosts` names it. In a copy
of the repository's `test/examples/04-academia` folder on drome's host:

```bash
drome install --image academia:0.10.1 --name academia --state-mib 4096 --spec drome/tools/academia.yaml -- academia serve
```

drome answers with the Tool `academia` and its six calls. academia also brings a skill,
[drome-train-model](Skills#train-a-model). Ask your assistant for it, in your project:

- *Install drome's skills in this project.*

It now names five skills, `drome-train-model` among them.

**Copy the data into your project**: `pairs.jsonl` and the folder `cases/`, from
`test/examples/04-academia`. `make_data.py` there writes both, the same every time.

**Now ask:**

- *Train a model on drome that sorts a customer's message into a queue and answers with the
  queue's code alone. The training examples are in `pairs.jsonl`, and 12 test cases are in
  `cases/`, each with the code a right answer is. Fine-tune SmolLM2-360M-Instruct, which I packed
  as `~/academia-work/smollm2-360m.tar` on drome's host. Judge the cases with a program. Call the model `smollm2-360m-queues`.*

It asks you a few things first, or proposes them: whether the examples are public (they are
made up, so yes), how many more cases the new version must pass (1), and how long drome's
question to you may wait (a day).

The skill then:

1. **Looks at what you have**: the tool `academia`, your models and datasets.
2. **Settles the test first.** It puts the 12 cases in a Dataset that no training can read, and
   writes a [Check](Concepts-and-Manifests#check) for them: academia answers each case with a
   model's weights, and a small program passes an answer that is exactly the case's code.
3. **Gets the data in.** It adds the cases and the training examples itself. For the packed
   model it gives you one line to type on drome's host, and asks you to paste what the line
   prints. Then it writes the Model, version 1, with the packed model as its weights.
4. **Sets the rule on your [Policy](Concepts-and-Manifests#policy)**, as its next version: a new
   version of the model is offered to you only if it passes at least one case more than the
   current one.
5. **Tries the test on the untrained model**, as a job. In our run it passed 0 of 12. The model
   fails the test, so drome asks whether to try again. Say *Fail it*: the job ends as `failed`,
   which is the right end for it.
6. **Runs a trial**: three training steps, which measure how long a step takes and how much
   memory the run needs. It sizes the full run from that.
7. **Runs the training**, and tells you the step count and the loss as they come.
8. **Shows you the comparison**: both versions' result on each of the 12 cases.

It shows you every file before it applies it, and applies it only on your yes.

**Decide.** When the new version wins, drome asks you whether to keep it. The assistant shows
you both versions' results and waits. Tell it:

- *Allow it.*

The model is then `smollm2-360m-queues@2`. The assistant answers drome only with your own word.
If the new version does not win, nothing changes and you are not asked.

The question waits a day, as the Policy now says. Without that line in the Policy it waits one
hour. After that it takes no answer, the job ends as `failed`, and the model stays as it was. In
our first run that day this happened. The way back is: *Apply the training job again.* drome
does not train twice: it keeps the first training's weights and only runs the comparison again,
which took five minutes.

If you will not be there when the question comes, give your answer ahead, with its condition.
In our run this worked:

- *If the run passes 10 or more of the 12 cases, I allow it. If it passes fewer, show me the
  results and wait.*

In our run the training took 600 steps and about three minutes on the Arc GPU, and cost nothing.
The trained version passed 10 of the 12 cases, each answer a code alone. The untrained one
passed none: it wrote sums, a made-up program, and *Your password is correct.* The two misses
were both billing messages that mention a receipt or a return, which went to `Q-RETN`. More
examples of that kind, and a second training, are how you would mend it.

Three things to know:

- **Training costs no money.** It runs on your own host. Its limits are time and memory, which
  the tool's file sets.
- **A trained version has no server.** drome holds its weights, with a file `model.gguf` among
  them that llama.cpp or Ollama can serve. To use it in a job, serve that file and
  [add it as a model](Skills#add-a-model).
- **The test decides, so keep it apart.** A case that is also in the training data proves
  nothing. drome refuses to let a training read the cases' Dataset.

One more, from our run: drome labelled version 2 `private` to its training jobs and `untrusted`,
though the data was public. A job that uses it is held to your Policy's rule for private data.

### Behind it

<details>
<summary>The files and the commands, for drome's host</summary>

The files are the ones our run's assistant wrote, kept in the repository's
`test/examples/04-academia/drome` folder. Type the commands on drome's host, in a copy of
`test/examples/04-academia`.

**The data.** `make_data.py` writes `pairs.jsonl` and `cases/`. A training example is one line,
a short chat that ends with the answer to learn:

```json
{"messages": [
  {"role": "system", "content": "You sort messages from a shop's customers. Answer with the code of the queue for the message, and nothing else."},
  {"role": "user", "content": "Hello, I was charged twice for the same order. Thanks."},
  {"role": "assistant", "content": "Q-BILL"}
]}
```

A case is the same without the answer, and with what a right answer is:

```json
{"messages": [
  {"role": "system", "content": "You sort messages from a shop's customers. Answer with the code of the queue for the message, and nothing else."},
  {"role": "user", "content": "The teapot came with a crack in the lid."}
], "expect": "Q-RETN"}
```

**The Datasets.** `drome/datasets/` holds three: the packed model, the training examples and the
cases. All are public. The cases' Dataset is also `evaluation-only`:

```yaml
apiVersion: drome/v0
kind: Dataset
metadata: { name: queue-cases, version: 1 }
spec:
  labels:
    confidentiality: { level: public }
    use: [evaluation-only]
    integrity: trusted
```

```bash
drome apply drome/datasets/*.yaml
drome dataset import queue-base-weights ~/academia-work/smollm2-360m.tar
drome dataset import queue-pairs pairs.jsonl
drome dataset import queue-cases cases/*.json
```

The first import prints the packed model's digest. It is the `weights` of
`drome/models/smollm2-360m-queues.yaml`; put yours in place of ours:

```yaml
apiVersion: drome/v0
kind: Model
metadata: { name: smollm2-360m-queues, version: 1 }
spec:
  weights: cdae33c980926525c4526a1d3c4870f02fecbd4fe311e7c292aa19fb3aabf357
  contextWindow: 8192
  price: { inputPerMTok: 0, outputPerMTok: 0 }
```

This Model has no `endpoint`: nothing serves it. It is only trained and judged.

**The Check.** `drome/checks/queue-held-out.yaml` names the cases, the call that answers them
and the program that judges the answers:

```yaml
apiVersion: drome/v0
kind: Check
metadata: { name: queue-held-out, version: 1 }
spec:
  cases: queue-cases
  call: { tool: academia.answer, output: weights, cases: cases }
  judge:
    program:
      image: docker.io/library/python:3.13-slim
      command: [python3, -c, "...passes a case when the answer is its code..."]
```

- `academia.answer` loads the weights once and answers every case. It runs in the tool's own
  unit, on the GPU.
- The judge runs after it, in a unit of its own. It reads the answers from
  `/run/drome/answers.jsonl`, one line a case with the case's number, and writes one line for
  each case to `/run/drome/results.jsonl`. The program is in the file, in full.
- The cases are in no file. The judge reads them with `drome-input`: `drome-input list` names
  each case, and `drome-input read` prints one. So what a right answer is stays in the case.

**The Policy.** `drome/policies/default.yaml` is the next version of the Policy `default`. It
keeps what tutorial 2 put there and makes the Check the bar for a new version of the model:

```yaml
apiVersion: drome/v0
kind: Policy
metadata: { name: default, version: 2 }
spec:
  placement:
    - { confidentiality: private, models: [qwen35-4b-homelab] }
  adoption:
    - kind: Model
      name: smollm2-360m-queues
      margin: 1
      cases:
        - { check: queue-held-out }
  questions: { deadlineSeconds: 86400, onExpiry: fail }
```

- `margin: 1` is how many cases more the new version must pass.
- `questions` gives you a day to answer any question asked under this Policy.
- Keep your own `placement` lines in the file, and give it the version after the one you have.

```bash
drome apply drome/models/smollm2-360m-queues.yaml drome/checks/queue-held-out.yaml drome/policies/default.yaml
```

**The test on the untrained model.** `drome/jobs/queue-dry-run.yaml` has one node. It reads the
Model's weights and hands them over as its answer, and the Check judges that answer:

```bash
drome apply drome/jobs/queue-dry-run.yaml
drome view queue-dry-run
```

The untrained model fails the Check, so the node asks whether to try again. Answer `fail`: the
job then ends as `failed`, which is the right end for it. What it gives you is the result of
each case, and the proof that the Check works before any training.

**The trial.** `drome/jobs/queue-trial.yaml` is the training with `"trial": 3` as its argument.
Its result is a report, not a model:

```bash
drome apply drome/jobs/queue-trial.yaml
drome view queue-trial
```

In our run the report gave 2.82 seconds for the slowest step, 8.7 seconds for a save, and 7,162
MiB of memory at the most, of the 8,192 the tool has.

**The training.** `drome/jobs/queue-train.yaml` has two nodes. The first calls the tool:

```yaml
- name: tune
  executes: program
  program:
    image: docker.io/library/python:3.13-slim
    command:
      - sh
      - -c
      - |
        set -e
        cd /tmp
        printf '%s' '{"epochs": 3, "checkpoint_every": 50}' > args.json
        drome-call --input model=smollm2-360m-queues --input examples=queue-pairs --output weights academia.train args.json
  tools: [academia]
  inputs:
    - { model: smollm2-360m-queues }
    - { dataset: queue-pairs }
  output: { strength: executable, checks: [drome/nonempty] }
  requests: none
  toolResources:
    academia: { maxRunSeconds: 2400 }
  resources: { cpus: 1, memoryMiB: 512, maxRunSeconds: 2700, maxWaitSeconds: 600 }
```

- [`drome-call`](Concepts-and-Manifests#a-program-calls-a-tool-drome-call) makes one call of a
  tool. `--input` gives the node's inputs to the call, and `--output weights` hands over what the
  call made.
- The training runs in the tool's own unit, with the GPU and memory of
  `drome/tools/academia.yaml`. The node only waits, so it needs no GPU.
- `epochs: 3` trains each of the 200 examples three times: 600 steps.

The second node, `register`, proposes the weights as the Model's next version:

```yaml
- name: register
  executes: program
  touches: effect
  registers: { kind: Model, name: smollm2-360m-queues }
  inputs:
    - { from: tune }
```

Its program, in full in the file, takes the digest of `tune`'s weights from `drome-input list`
and calls drome's tool `drome_register` with it, through `drome-call`. When you answer, drome
starts the node once more. The program then finds your answer as `answered` in its attempt, and
registers nothing again.

```bash
drome apply drome/jobs/queue-train.yaml
drome view queue-train
```

**The comparison and your answer.** drome runs the Check on both versions. If the new one wins, a
question waits for you:

```bash
drome requests
drome response <job> <question> allow
```

**What you should see.** The training's status counts its steps, `step 200 of 600, loss 0.01`,
and changes at each checkpoint. In our run the loss fell from 0.26 at step 50 to under 0.001,
and the 600 steps took about three minutes. The comparison then took about two minutes, most of
it the untrained version's long answers. The question named 10 passes of 12 for version 2 and 0
of 12 for version 1.

</details>

---

## 5. A photo from your phone, with panorama

You install [panorama](Tools#panorama), the family's Android app, as a tool of drome. Then you
take a photo of something on your desk with your phone. Your assistant receives the photo
through drome, tells you what it is, finds its specifications on the web, opens the maker's page
beside the chat, and posts the page's address back to your phone.

| What | Which | What it does here |
|---|---|---|
| The app | panorama 0.1.0, on a phone with Android 13 | sends your photo, and shows what the assistant posts |
| The tool | `panorama`, at `mcp://<phone>:8770/mcp` | drome's two calls to the phone: `panorama.messages` and `panorama.post` |
| Your assistant | Claude, in the Claude desktop app | reads the photo, searches the web, opens the page |

> Run on drome 0.2.0 on 2026-12-22, with the sentence below, in the Claude desktop app. The
> picture is from a first run the day before, in which the photo reached the assistant over
> panorama's own connection, not through drome. Not tried in that run: the commands of "Behind
> it". Whether the phone read the post aloud was not noted.

### Ask your assistant

Three things come first: the app, a connection, and the tool.

**1. The app.** The phone needs Android 13 or later, and a computer with `adb` to install the
app over USB. Turn on USB debugging on the phone, then download the app from panorama's release,
check it, and install it:

```bash
curl -fLO https://github.com/juanpons/panorama/releases/download/panorama-v0.1.0/panorama-0.1.0.apk
curl -fLO https://github.com/juanpons/panorama/releases/download/panorama-v0.1.0/SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
adb install -r panorama-0.1.0.apk
```

Open **panorama** on the phone and switch **Serving** on. Its main screen shows the address that
programs reach, on port 8770. The phone and drome's host must reach each other: the same Wi-Fi,
or a VPN both are on.

**2. A connection.** Each program you let in is a connection, with a conversation of its own. On
the phone, touch **Add connection** and name it `drome`. panorama shows the connection's token,
once. Give it to drome on drome's host, as a [Secret](Concepts-and-Manifests#storing-a-secret):

```bash
read -rs T && printf %s "$T" | drome secret set panorama-token --stdin; unset T
```

The line waits without a prompt. Type or paste the token, then press Enter. Nothing is shown,
and the token goes into no file.

**3. The tool.** This is the owner's to do, once. On drome's host, with your phone's address in place of `<phone-address>`:

```bash
drome install mcp://<phone-address>:8770/mcp --credential panorama-token
```

drome reads the tool's calls and its skill from the phone itself, and answers:

```json
{"calls":[{"class":"reads","name":"messages"},{"class":"acts","name":"post","riskClass":"message-person"}],"project":"default","skills":["panorama"],"tool":"panorama","version":1}
```

**Give your assistant the skill.** In your project, ask:

- *Install drome's skills in this project.*

It now names `panorama` among them. Start a new chat in the project, so that the skill is loaded.

**Now ask:**

- *Wait for a photo from the phone, via drome, and tell me what it is. Find the specs, and open
  reference web page in preview. Post the page address back to the phone.*

Then open the conversation `drome` in panorama, take a photo there, and send it. Ours was of a
mouse on a desk.

The assistant then:

1. **Waits** in the conversation, with `panorama.messages`.
2. **Reads the photo** when it comes. drome fetches it from the phone and keeps it, and the
   assistant reads it from drome.
3. **Tells you what it sees**: in our run a Logitech Lift Left, the left-handed vertical mouse,
   in graphite.
4. **Searches the web** for its specifications, and opens the maker's page in the preview.
5. **Posts to the phone**, with `panorama.post`: the name, and the page's address.

It prints each entry of the conversation in the chat, as `[panorama] person sent a photo (8)`
and `[panorama] you: ...`, so the chat shows what the phone shows.

<p align="center"><img src="images/tutorial-5-mouse-preview.png" alt="The assistant's chat with the photo of the mouse, and Logitech's page for it in the preview" width="700"></p>

On the phone, the post appears in the conversation `drome`, with the address as a link that
opens in the phone's browser. In our run the post came 32 seconds after the photo.

Five things to know:

- **Only you start it.** panorama never calls anyone, and no program can turn on the phone's
  camera or microphone. So the assistant must already be waiting when you send the photo. You
  can also say what you want on the phone: hold the microphone in the conversation and speak.
  The assistant reads it as text.
- **Say "via drome" if your assistant has two ways.** panorama can also be connected to Claude
  directly, as a connection of its own. Our app had both, and at first the assistant used the
  direct one: it waited in another conversation, and drome saw nothing.
- **A conversation keeps its entries.** A first read gives all of them, old photos included. Ask
  for a new photo, as the sentence does, and the assistant takes the newest.
- **The post asks no approval here.** `post` acts on the world, and a call that your own
  assistant makes is made at once. In a job it is different: the node's `approval` and your
  [Policy](Concepts-and-Manifests#policy) decide. See
  [Use it from a job](Tools#use-it-from-a-job).
- **What comes from the phone is private.** drome labels every answer of the tool `private` to
  the project and `untrusted`. A job that reads it is held to your Policy's rule for private
  content, so the photo goes to no cloud model unless you allow it.

One more, from our run. After you update drome on its host, quit your assistant's app and open
it again. A new chat is not enough: the app keeps its old connection to drome.

### Behind it

<details>
<summary>The tool, the files and the commands, for drome's host</summary>

Type the commands on drome's host, in a copy of the repository's `test/examples/05-panorama`
folder.

**The tool.** No file of yours makes it: panorama serves its own template, and `drome install`
reads it from the phone. `tool.yaml` is a copy of it, to read:

```yaml
apiVersion: drome/v0
kind: Tool
metadata: { name: panorama }
spec:
  calls:
    messages: { class: reads }
    post:
      class: acts
      riskClass: message-person
      idempotencyKey: supported
      compensation: { reason: "A post is shown and read aloud to the person at once; the person can erase it, but it cannot be unsent." }
```

- `messages` only reads. `post` is `acts`: it changes something outside drome, here what a
  person sees and hears.
- `compensation` says what cannot be undone: a post cannot be unsent.

List what you may call:

```bash
drome calls
```

The answer has `panorama.messages` and `panorama.post`, each with its class and the parameters
the phone declares.

**Reading.** A call's arguments are one JSON object in a file. `messages.json` asks for the
entries above number 7, and waits up to 300 seconds for one:

```json
{"after": 7, "wait": 300}
```

```bash
drome call panorama.messages messages.json
```

Send a photo while it waits. The answer holds the new entry:

```json
{"seq": 8, "from": "person", "kind": "photo", "at": "2026-12-22T00:04:14.309Z",
 "image": {"artifact": "sha256:601f938c...", "bytes": 1349912, "mediaType": "image/jpeg"}}
```

- `from` is `person` for what you sent, and the connection's name for what was posted.
- `kind` is `text`, `voice` or `photo`. A `voice` entry holds what you said, as text recognised
  on the phone.
- `image` names the photo by its digest. drome has already fetched it from the phone.

**The photo.** Read it by its digest:

```bash
drome artifact sha256:601f938c... > photo.jpg
```

An assistant reads it with drome's tool `artifact`, which answers a picture as an image, up to
8 MiB. The phone sends the photo whole: ours was 1.3 MB.

**Posting.** `post.json` is what our assistant posted:

```json
{"text": "That's a Logitech Lift Left vertical ergonomic mouse, in graphite. Logitech's page: https://www.logitech.com/en-us/shop/p/lift-vertical-ergonomic-mouse.910-006467"}
```

```bash
drome call panorama.post post.json
```

The answer is the entry's number, `{"seq": 9}`. The phone shows the text and reads it aloud,
leaving the address out of the reading. With `"speak": false` it only shows it.

**The record.** drome keeps every call, with who made it and how it ended:

```bash
drome calls --made
```

**What you should see.** Our run's three calls:

| Time (UTC) | Call | What it did |
|---|---|---|
| 00:04:10 | `panorama.messages` | read the entries so far |
| 00:04:14 | `panorama.messages` | waited, and was answered by photo 8 in the same second |
| 00:04:47 | `panorama.post` | posted the name and the address, entry 9 |

**From a job.** A node reaches the phone when it lists the tool, as `tools: [panorama]`. See
[Use it from a job](Tools#use-it-from-a-job).

</details>
