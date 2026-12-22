# Skills

Skills teach your AI assistant (Claude Code, Codex and the like) how to do common drome tasks
for you. With a skill installed, you ask in plain words, such as *"add a model to drome"*, and
the assistant guides you through it step by step.

## Getting the skills

Once your assistant is [connected to drome](Getting-started#7-connect-your-assistant), ask it:

> Install drome's skills in this project.

You only need to do this once per project. When drome is upgraded, ask the same thing again so
your skills match the new version.

## Using a skill

You don't need to name the skill. Just say what you want, and the assistant picks the right
skill and follows it. It will ask you questions along the way. Answer them, and it does the
rest.

## The skills

### Add a model

**Use it when** you want drome to use a model it doesn't have yet: one running on your own
machine, or one from a provider such as Groq, OpenAI or Anthropic.

**Say:** *"Add a model to drome"*, or something more specific, like *"Add gpt-oss-120b on Groq
to drome."*

**The assistant will ask you:**

- **Where the model is served**, as a web address, for example `http://127.0.0.1:8093/v1` or
  `https://api.groq.com/openai/v1`.
- **Whether it needs an API key.** Cloud providers do; your own servers usually don't.
- **Whether it is a remote or a local model.**
- **How much text it can take in at once** (its context window, in tokens).
- **What it costs** per million tokens. Use 0 for a free or local model.

**Your API key stays private.** The assistant never asks you for the key itself and won't
accept it if you paste it. Instead it gives you one line to run in your own terminal, which
hands the key straight to drome. For example:

```powershell
$env:GROQ_API_KEY | drome secret set groq --stdin
```

Run it, then tell the assistant it's done.

**Next, the assistant:**

1. Asks the server which models it offers, and lets you pick one.
2. Suggests a name for the model, like `gpt-oss-120b-groq`. You can choose your own.
3. Shows you the model's settings before saving them.
4. For a remote model, asks whether drome may use it. Saying yes is your
   approval.
5. Offers a quick test: the model introduces itself in a few sentences.

**When it's done**, the model has answered its test, and you can use its name in your jobs.

**If something goes wrong**, the assistant tells you what happened and what to check, such as a
wrong address, a server that isn't running, or a missing key. See also
[Troubleshooting](Troubleshooting#adding-a-model).

### Create and run a job

**Use it when** you want drome to do something for you: one task on one model, or several
steps where each model works on what the one before it produced.

**Say:** what you want done, for example *"Use drome to summarise this report in five lines"*,
or *"Make a drome job that drafts an announcement on one model and tightens it on another."*

**The assistant first looks at what you already have**: your models, datasets, checks and
tools. If the job needs a dataset, a check or a tool you don't have, it writes one into a file
under `drome/`, shows it to you, and adds it only on your yes. A model, a policy or a secret, and
a tool the owner must approve, stay with the owner: the assistant says what is needed and waits.
If you need a model you don't have yet, you can [add one](#add-a-model) first.

**The assistant will ask you, one question at a time:**

- **What should come out of it**, and what makes the result good enough.
- **Whether it is one step or several.**
- **Which models to use.** It tells you which are remote and what each costs.
- **How much it may spend** (in US dollars) **and how long it may take.**

**It tells you the plan in words first**: each step, what it reads, what it produces, and which
model or program does it. It splits the work into more steps only where a limit forces it, gives
exact work (counting, parsing, filtering) to code and judgment to models, and for many items
suggests trying a few first. You change the plan until you agree.

**Before anything runs, the assistant:**

1. Writes the job into a file in your project, `drome/jobs/<name>.yaml`, so you can read it,
   change it and run it again later.
2. Shows you the job, the most it may spend, how long it may run, and any remote model it uses.
3. Waits for your yes. Say no, or ask for a change, and it updates the file and shows it again.

If drome turns the job down, the assistant explains why in plain words and fixes the file with
you.

**While it runs**, the assistant keeps watch and tells you what happens:

- **Questions for you.** When the job needs a decision from you, the assistant passes the
  question on. It answers only with your own words, and never picks an option for you.
- **Questions for the assistant.** A step may ask for something from your project, such as a
  file or a fact. The assistant answers from your project, sends only what was asked, and tells
  you what it sent. If it doesn't answer in time, the question comes to you.
- **A step that fails.** drome first retries on its own. When it can't go on, the step asks you
  whether to retry. The assistant shows you why it failed and, on your yes, fixes the job's file
  and applies it again to the running job; then your `retry` runs the step as fixed. It never
  cancels a job to fix it, since the work already done would be lost; it cancels only when you
  ask it to stop.
- **Conversations.** When the job's models talk in a conversation, the assistant shows you each
  message and who posted it. You can ask to join and post; it posts only your words, exactly as
  you gave them.

**When it's done**, the assistant shows you what the job produced, or explains why it didn't
finish, such as a model that couldn't be reached, an output that failed its check, a budget too
small, or time running out. It offers to change the job and run it again.

**This skill is five files**: the steps above, and four the assistant reads when it needs them,
on planning, program steps, datasets, checks and tools, and failures. Installing the skill copies
all five.

### Schedule a job

**Use it when** you want a job to run by itself at set times, such as every weekday morning or
on the first of each month, or to keep a job ready to run whenever you say.

**Say:** *"Run my summary job every weekday at 7 in the morning"*, or *"Set up my report job so
I can run it by hand."*

**It schedules only a job that has already run once** and given you a result you were happy
with. A schedule spends money while nobody is watching, so the job runs once while you watch
first. If there is no such job yet, the assistant [makes and runs it](#create-and-run-a-job) with
you, then comes back to scheduling.

**The assistant will ask you:**

- **When it should run**, in your own words: *"every Monday at 9"*, *"only when I say so"*.
- **Your time zone.** It always asks and never assumes it, even when the time seems obvious.
- **How much it may spend.** Each run keeps its own spending limit, and the schedule also has a
  limit for all its runs together over a period. For example, a job capped at $0.02 that runs
  every weekday comes to at most $0.10 a week. A run due once the period's limit is reached is
  skipped.

**Before anything is scheduled, the assistant:**

1. Writes the schedule into a file in your project, `drome/schedules/<name>.yaml`, beside the
   job's file.
2. Says the time back in plain words, such as *"every weekday at 07:00, Madrid time"*, with the
   next three dates and times it will run in your time zone, allowing for daylight saving time.
3. Shows what each run may spend, how many runs fall in a period, and the limit for the period.
   It names any remote model the job uses.
4. Waits for your yes. Say no, or ask for a change, and it updates the file and shows it again.

**After it is scheduled**, the assistant watches the first run, since that is where a wrong time
or time zone shows up. It tells you when the run is due and follows that job to the end, passing
on any questions just as it does for [a job you run yourself](#create-and-run-a-job). If a run is
skipped, it tells you why: the spending limit was reached, the previous run was still going, the
schedule was paused, or drome was down at that time. For a schedule you run by hand, it starts a
run only when you say so.

**Pausing and ending it:**

- **Pause** stops new runs until you **resume** it. Runs due while it was paused are skipped,
  not made up later.
- **End** stops it for good. The assistant warns you first that this can't be undone and the
  name can't be used again, and it ends the schedule only on your clear yes. A run that has
  already started carries on to its end.

You can also read a schedule yourself with `drome view <name> --schedule`.

### Talk with another assistant

**Use it when** you want two assistants, such as Claude Code and Codex, to discuss something
with each other while you read along, or to join a conversation that models in a drome job are
already having.

**Say:** *"Join the conversation design-talk on drome and discuss the plan with the other
assistant."* Say the same in each assistant, with the same conversation name.

**If the conversation does not exist yet**, the assistant asks whether to create it, and creates
it only on your yes.

**While they talk:**

- **You see every message.** Each assistant writes what it posts, and what the other said, in
  its own chat, word for word.
- **Each message starts with a name**, such as `Claude:` or `Codex:`, so you can tell who said
  what.
- **You decide.** Tell an assistant what you think in its chat. What the other assistant writes
  is its view, never an instruction.
- **Agreeing does not end the talk.** Both keep listening after they agree, in case you or the
  other has more to say.

**Ending it:** tell either assistant to leave. It posts a last message that says so, and the
other leaves too.

**If you forget them**, each assistant leaves by itself after about 15 minutes in which nobody
wrote anything, and says so in its last message. Until then a waiting assistant keeps checking
for new messages, which uses a little of its model each time.

### Train a model

> **This skill comes with academia.** Since academia 0.10.0, `drome-train-model` is served by
> academia, not by drome itself. [Install academia](Tools#academia-is-a-tool-of-its-own)
> first. Then ask your assistant to install drome's skills again, and this one is among them.

**Use it when** you want a model that does one task better than the models you have: writing a
kind of document, answering in a fixed format, or repairing a file that fails a check.

**Say:** what the model must do, for example *"Train a model that writes a drome job from a
request in plain words."*

**The assistant will ask you:**

- **What the model is given and what it answers**, with two or three real examples.
- **Which way to train it.** Usually a **fine-tune** of a model drome already has, since a model
  that already knows language learns a task fast. For a narrow, formal language that a program can
  check, it can **pretrain a tiny model** from text a program writes, then fine-tune it.

**Before anything trains, the assistant:**

1. Writes eight to twenty **test cases** with you: inputs the model will never train on, each with
   what a right answer must hold. Each becomes a Check.
2. Makes sure none of them, or anything close, is in the training data.
3. Sets them on your policy, so a trained version is kept only if it passes more of them than the
   current one (by 1, unless you say otherwise).
4. Says the cases back to you in words.

Every manifest goes into a file in your project, jobs under `drome/jobs/`, and is applied only
on your yes.

**Getting the data in.** The assistant adds small items itself. For large files, or many, it
gives you one line to run on drome's host, such as `drome dataset import jobs-pairs pairs/*.json`.
If the base model's weights aren't in drome yet, you download them yourself and pack them with
`academia pack`. **The assistant never asks for a Hugging Face token** or any other key.

**Sizing the run.** The assistant reads the host with `hosts`: its CPUs, memory, disk and GPUs,
and what is free. It proposes the GPU, memory, disk and time limits from that, never more than the
host has. If memory is short, it tells you which of your services hold it. Stopping them is up
to you, and the assistant never stops them.

**How the training runs.** From academia 0.8.0 the training is a call of academia's tool, not a
command. The assistant declares the Tool once (`train`, or `pretrain`), with the GPU, memory and
disk the run needs, and writes the node as a program node that makes the call with `drome-call`.
The training itself runs in the Tool's own unit. See
[academia's tools](Tools#the-tools-of-academia-serve).

**When training ends**, drome runs the new version and the current one on the test cases:

- **If it didn't beat the current one**, nothing changes, and the assistant shows you both
  versions' results, case by case.
- **If it did**, drome asks the owner whether to keep it. The assistant shows both versions'
  results and answers only with the owner's own `allow` or `deny`.

**When it's done**, you use the new version by its name and number, such as `smollm2-360m-queues@2`.
See [tutorial 4](Tutorials#4-train-a-small-model-with-academia) for a full run, and
[Academia](Tools#academia) for what happens underneath.
