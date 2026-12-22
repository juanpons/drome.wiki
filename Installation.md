# Installation: reference

To install drome, follow [Getting started](Getting-started): it has every step, with
upgrading and uninstalling. This page is the reference for what Getting started leaves out:
the options of `drome serve`, GPUs and KVM, Claude through Claude Code, MCP clients other than
Claude Code, the CLI from another machine and the Python client.

drome is one binary, with a second beside it on its host: `agora`, the service that holds
conversations, which drome starts and stops itself. On its host, drome runs as a service and
listens on a Unix socket. On any machine, the `drome` binary alone is also the CLI and the MCP
server. Harnesses on other machines
start `drome mcp` over ssh, so nothing listens on the network.

```
 your laptop                          drome's host (Linux)
 ┌────────────────────┐   ssh    ┌────────────────────────────────────────┐
 │ Claude Code / Codex│ ───────► │ drome mcp ──┐                          │
 │ (MCP client)       │          │ drome <cmd> ┼─► /run/drome/api.sock    │
 └────────────────────┘          │ Python      ┘        │                 │
                                 │               drome serve ─► containerd│
                                 │                    │                    │
                                 │          model servers, MCP tools       │
                                 └────────────────────────────────────────┘
```

## Check images

The binary carries everything it needs, including the agent loop, which it builds into a
container image and imports into containerd itself. Nothing is pulled for agents. **Check
images** are different: the images your Checks name must already be in containerd's namespace
`drome`:

```bash
sudo ctr -n drome image pull docker.io/library/busybox:1.37
```

## `drome serve` options

The state directory holds drome's database, its artifact store and its attempts' directories.
A restart is the same command over the same directory: drome recovers before it answers its
first request.

| Option | What it does |
|---|---|
| `--state <dir>` | The state directory (required) |
| `--socket <path>` | The API socket; default `/run/drome/api.sock` |
| `--owner <user>` | The owner: the one user who declares Projects, writes the `shared` project, approves outside models and tools, and calls `endpoint_models`. Without it, every member of the group `drome` is the owner. The owner's policy is the Policy named `owner` in `shared`: apply it and it is in force, with no restart (before 0.2.0 it was named by `--owner-policy`, which `drome serve` no longer takes) |
| `--runners <n>` | How many runners start attempts; default 1 |
| `--gpus <n>` | How many GPUs the host offers to nodes that ask for one |
| `--host-resources <file>` | A file declaring what the host offers: CPUs, memory, disk, GPUs and KVM (see [Declaring GPUs](#declaring-gpus) and [Declaring KVM](#declaring-kvm)) |
| `--host-name <name>` | This host's name in records; default the machine's name |
| `--gpu-probe-seconds <s>` | How long a [GPU probe](Tools#the-gpu-probe) may run; default 120 |
| `--notify <tool>` | The base policy's notification channel |
| `--scheduling-agent <user>` | The user acting as the scheduling agent. Questions are offered to it before a person, and Schedules it declares wait for the owner's approval |
| `--question-deadline <s> --on-expiry fail\|cancelSubgraph` | The base policy's question deadline and what happens when it passes (both or neither) |
| `--insecure-registry <host:port>` | A registry reached over plain HTTP; repeatable |

## Declaring GPUs

The `--host-resources` file is JSON. Each GPU has a `kind`, which nodes ask for as `gpuKind`, and
its device nodes. Two fields are optional:

| Field | What it is |
|---|---|
| `kind` | A name of your choosing, such as `arc` or `gtx1650` |
| `devices` | The GPU's device nodes; each must exist, and have a group other than root's that can read and write it (see [The device group](#the-device-group)) |
| `libraries` | Host folders bound read-only into every unit given the GPU, such as CUDA's driver library folder |
| `backend` | The GPU's backend, such as `xpu` or `cuda`, compared with an image's `org.drome.gpu.backend` |

```json
{
  "cpus": 8, "memoryMiB": 32768, "diskMiB": 100000,
  "gpus": [ { "kind": "arc", "devices": ["/dev/dri/renderD128"], "backend": "xpu" } ]
}
```

drome refuses to start when a device or a library folder doesn't exist. `GET /v0/hosts` shows
each GPU with its libraries, backend and facts. See [The GPU probe](Tools#the-gpu-probe)
and [NVIDIA GPUs through CUDA](Tools#nvidia-gpus-through-cuda).

### The device group

drome runs each unit in its own user namespace, so the unit's user isn't one of the host's users,
and a device's owner and "other" permissions don't apply to it. drome lets a unit open its GPU
through the device's **group** instead: the unit's user namespace maps that one host group, and
the unit's process holds it. So:

- Each device must have a group other than root's, and that group must be able to read and write
  it. Otherwise drome refuses to start, naming the device.
- drome's own user doesn't need to be in that group, and no other user of the host gains access:
  only the units given the GPU hold the group, while they run.
- Most distributions already ship GPU devices this way, such as `/dev/dri/renderD128` as
  `root:render 0660`, so there's nothing to change. A device owned by root's group, such as
  `/dev/dxg` under WSL 2, needs a group first, for example with a tmpfiles rule `z /dev/dxg 0660
  root render -` (see [NVIDIA GPUs through CUDA](Tools#nvidia-gpus-through-cuda)).

## Declaring KVM

A VM sandbox (a `sandbox` Tool declaring `vm`) boots its VM with QEMU inside its unit. With KVM it
runs at the host's speed; without it QEMU emulates, several times slower. To offer KVM, add
`"kvm": true` to the `--host-resources` file:

```json
{ "cpus": 8, "memoryMiB": 32768, "kvm": true }
```

- The host needs `/dev/kvm`: virtualization turned on in the firmware, and the `kvm_intel` or
  `kvm_amd` module loaded.
- `/dev/kvm` follows [the device group](#the-device-group) rule: a group other than root's that can
  read and write it. Ubuntu, Debian and Fedora ship it as `root:kvm`, so there's nothing to change.
  drome's own user doesn't need to be in `kvm`: only the VM sandbox units given KVM hold that group.
- Otherwise drome refuses to start, saying what's wrong. Removing `kvm` from the file lets drome
  start, with VM sandboxes emulated.
- `GET /v0/hosts` shows `resources.kvm`. A Tool declaring `vm.kvm: true` is refused `no-kvm` on a
  host that doesn't list it.
- If a VM sandbox is given KVM but its boot can't use it, the boot fails `kvm-unusable` rather than
  emulate. Declaring `vm.kvm: false` in the Tool boots it emulated.

## Optional: Claude through Claude Code

drome can use Claude models through **Claude Code** on drome's host, signed in with your Claude
subscription, with no API key. drome runs `claude -p` once per request and records every
request Claude Code sends Anthropic. See [Claude through Claude Code](Concepts-and-Manifests#claude-through-claude-code)
for what drome lets it do.

> Whether Anthropic's terms allow your subscription to serve drome is yours to check.

Do this once, on drome's host, as the user drome runs as:

1. **Install Claude Code and sign in** with `claude`, as you would anywhere.
2. **Copy the login into drome's state directory.** drome gives Claude Code this folder and
   nothing else of yours:

   ```bash
   install -d -m 700 ~/drome/state/claude-code && install -m 600 ~/.claude/.credentials.json ~/drome/state/claude-code/
   ```

   Claude Code refreshes the login and writes it back there. If you also use the same login
   elsewhere, one of the two may be signed out; then copy a fresh login.
3. **Put `claude` on drome's `PATH`, pinned to one version.** The service's `PATH` lacks
   `~/.local/bin`, so link the installed version into `/usr/local/bin`:

   ```bash
   sudo ln -sf ~/.local/share/claude/versions/<version> /usr/local/bin/claude && claude --version
   ```

   Linking the version, not the launcher, keeps drome on it when your own Claude Code updates.
   The Model names that version, and drome refuses to run any other.
4. **Declare a Model** with `endpoint: "claude-code:"` (see
   [Claude through Claude Code](Concepts-and-Manifests#claude-through-claude-code)), apply it,
   and approve it: Anthropic serves it, so it is outside your trust boundary.

## Connecting MCP clients

[Getting started, step 7](Getting-started#7-connect-your-assistant) connects Claude Code and
installs drome's skills. This section is the reference for that connection, for Claude Code and
for the other clients.

Every harness starts the same process, `drome mcp`, which serves MCP over stdin and stdout. On
drome's own host it runs directly. From another machine it runs over ssh, using a key held by
your ssh agent. Add a `Host` entry to `~/.ssh/config` for drome's host, say `drome-host`, so the
commands below stay short.

Check it by hand first. The command must run without a prompt:

```bash
ssh -o BatchMode=yes drome-host drome/bin/drome build
```

### Claude Code

```bash
claude mcp add --scope user drome -- ssh -o BatchMode=yes drome-host drome/bin/drome mcp
```

On Windows, give the full path of Windows' OpenSSH, so the MCP server uses the Windows ssh
agent (Git Bash's ssh cannot reach it):

```powershell
claude mcp add --scope user drome '--' C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes drome-host drome/bin/drome mcp
```

The `--` is quoted because PowerShell drops a bare one. `--scope user` makes drome available
in all your projects; without it, drome is added only for the folder where you run the command.

In `.mcp.json` or `~/.claude.json` the entry looks like this:

```json
{
  "mcpServers": {
    "drome": {
      "type": "stdio",
      "command": "ssh",
      "args": ["-o", "BatchMode=yes", "drome-host", "drome/bin/drome", "mcp"]
    }
  }
}
```

On Windows the command is the full path, `"C:\\Windows\\System32\\OpenSSH\\ssh.exe"`.

After drome is upgraded on its host, restart your assistant: a session keeps the tool list it
was given when it started. In the Claude desktop app, quit the app and open it again, since a new
chat reuses the old connection.

### Codex

In `~/.codex/config.toml`, or `.codex/config.toml` in the project:

```toml
[mcp_servers.drome]
command = "ssh"
args = ["-o", "BatchMode=yes", "drome-host", "drome/bin/drome", "mcp"]
```

### Claude Desktop, Cursor, VS Code and other MCP clients

Any client that starts a stdio MCP server takes the same command and arguments. For Claude
Desktop, add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "drome": {
      "command": "ssh",
      "args": ["-o", "BatchMode=yes", "drome-host", "drome/bin/drome", "mcp"]
    }
  }
}
```

On Windows, give the full path of Windows' OpenSSH as the command, as for Claude Code:
`"command": "C:\\Windows\\System32\\OpenSSH\\ssh.exe"`.

Cursor (`.cursor/mcp.json`) uses the same `mcpServers` shape. VS Code (`.vscode/mcp.json`) names
the map `servers` and adds `"type": "stdio"`.

## The CLI from another machine

The CLI talks only to the local socket, so from another machine run it over ssh:

```bash
ssh drome-host drome/bin/drome view <job>
```

## Python

The Python client is in `code/python/` (Python 3.10 or newer, no dependencies). It runs on
drome's host, against the socket:

```bash
pip install ./code/python
```

```python
import drome

client = drome.Client(socket="/run/drome/api.sock")
answers = client.apply(open("job.yaml").read())   # one answer per object
```

`drome.manifests` has a class for every manifest kind, generated from the schema. A refusal is
raised as `drome.Refused`, carrying drome's reasons, and a socket that does not answer as
`drome.NotReachable`. `client.view(job=..., follow=True)` streams a job's records as they are
written, which the MCP server cannot do. The client also reaches parts of the API the CLI and
MCP server don't expose: labels, lineage, datasets, projects, erasure and more. See
[MCP and CLI](MCP-and-CLI#python).

## Next

[Your first model and job](Your-first-model-and-job) adds a model and runs a job on the drome
you installed.
