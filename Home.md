# drome user guide

**drome** runs agentic work as a graph. You describe a job in YAML: nodes, each run by a model
or a program, joined by edges. drome then runs it on local and remote models under a budget, a
policy and an acceptance contract. Every step is recorded, so each result comes with a receipt
showing how it was made.

You drive drome from your AI harness (Claude Code, Codex or any MCP client), from its CLI, or
from Python. The harness hands work to drome. drome runs it on a swarm of models in containers,
which reach the outside world only through drome's tools.

## What drome gives you

- **Jobs as graphs.** A job is a YAML manifest: nodes, edges, a budget and the contract its
  result must pass. Agents can add nodes while the job runs, and every change is recorded as
  lineage.
- **Any model, one gateway.** Any OpenAI-compatible server can be a model: llama-server, Ollama,
  Groq, OpenAI, OpenRouter, Anthropic and others. Claude can also run through
  [Claude Code](Concepts-and-Manifests#claude-through-claude-code) with your subscription. You
  decide which models sit inside your trust boundary.
- **Outputs that are checked.** A node's output is checked by a program in its own container
  before anything can read it. When a check fails, drome moves the work to another model.
- **Data that knows where it may go.** Every artifact has labels: who may see it, what it may be
  used for, and whether it can be trusted. drome computes the labels from what each step read,
  so private data cannot reach a model your policy doesn't allow.
- **Code and machines to test against.** A node can run code in a throwaway sandbox, boot a VM
  from a disk image there, or run commands on listed hosts over ssh, each call recorded.
- **Guardrails.** Cost caps, deadlines, policies, and approvals for anything that acts on the
  world. Secrets never reach a model.
- **Nothing leaves unless declared.** A job delivers only what its manifest says it delivers.

## This guide

| Page | What it covers |
|---|---|
| [Getting started](Getting-started) | Install, run as a service, connect an assistant, upgrade, uninstall |
| [Your first model and job](Your-first-model-and-job) | Add a model, run the hello job, read its result and receipt |
| [Skills](Skills) | The Agent Skills drome serves to your harness, and how to install them |
| [Tutorials](Tutorials) | Ten worked examples, from "hello" to training models on Intel and NVIDIA GPUs |
| [Concepts and Manifests](Concepts-and-Manifests) | Jobs, nodes, artifacts, labels, contracts and budgets, and every manifest kind |
| [Tools: Agora, Academia and Panorama](Tools) | The tools made for drome: conversations between running models, training a model on your examples, and reaching a person on their phone |
| [MCP and CLI](MCP-and-CLI) | Every MCP tool and CLI command, with its arguments |
| [Installation: reference](Installation) | The options of `drome serve`, GPUs and KVM, Claude through Claude Code, other MCP clients and Python |
| [Troubleshooting](Troubleshooting) | Refusals, failures, and what to check first |

## Quick start

Once drome is [installed](Getting-started) and your harness is connected, three steps get a first
answer from a model.

1. **Add a model.** Ask your harness to "add a model to drome". The
   [drome-add-model](Skills#add-a-model) skill walks you through it.
2. **Apply a hello job.** Ask your harness to "use drome to have a model introduce itself", and
   the [drome-create-job](Skills#create-and-run-a-job) skill writes and runs it with you. Or
   apply it yourself:

   ```yaml
   apiVersion: drome/v0
   kind: Job
   metadata: { name: hello, version: 1 }
   spec:
     nodes:
       - name: hello
         executes: agent
         model: <your-model>
         task: Introduce yourself in two or three sentences.
     budget: { costCapUsd: 0.01, deadlineSeconds: 600 }
   ```

3. **Read it.** Call `view` with the job id that `apply` returned: first `show: status`, then
   `show: result`.

drome fills in everything this job leaves out: instructions, the output and acceptance
contracts, the result node, and the approver. See
[Defaults](Concepts-and-Manifests#defaults).
