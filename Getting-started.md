# Getting started

This page takes you from nothing to a running drome that your assistant (Claude Code, Codex, ...)
can use. It takes about fifteen minutes. The next page,
[Your first model and job](Your-first-model-and-job), gets a first answer from a model.

## What you are installing

drome runs on one Linux machine, its **host**. Two programs are installed there, side by side:

- `drome` is the service. The same file is also the command line and the server your assistant
  talks to.
- `agora` holds conversations between models. drome starts and stops it by itself. You never
  run it yourself, but drome won't start without it.

drome runs every model's work in a container, through **containerd**. Nothing listens on the
network: drome answers on a Unix socket, and an assistant on another machine reaches it over
ssh.

```
 your computer                        drome's host (Linux)
 ┌─────────────────────┐   ssh    ┌─────────────────────────────────────────┐
 │ Claude Code / Codex │ ───────► │ drome mcp ──┐                           │
 │ (your assistant)    │          │ drome <cmd> ┴─► /run/drome/api.sock     │
 └─────────────────────┘          │                      │                  │
                                  │         drome serve ─┴─► containerd     │
                                  │              │                          │
                                  │      model servers, tools               │
                                  └─────────────────────────────────────────┘
```

Your computer and drome's host can be the same machine.

## Before you start

You need:

- **Linux on x86_64 with glibc 2.39 or newer.** Ubuntu 24.04 is the system drome is built and
  tested on. On an older system, [build from source](#build-from-source).
- **containerd 2.x.** Step 1 installs it.
- **An ordinary user with `sudo`.** drome itself never runs as root.
- **A model to talk to.** Either a model server on the host, such as
  [Ollama](https://ollama.com) or llama.cpp's `llama-server`, or an API key for a cloud
  provider. You can install drome first and sort this out on the next page.

## 1. Install containerd

Skip this step if `containerd --version` already prints a version 2.

```bash
sudo apt update && sudo apt install -y containerd
containerd --version
```

If your system's package is older than 2.0, install `containerd.io` from
[Docker's package repository](https://docs.docker.com/engine/install/ubuntu/) instead. You don't
need Docker itself.

## 2. Create the two groups

drome uses two Unix groups. Members of `containerd` may use containerd's socket. Members of
`drome` may use drome's socket.

```bash
sudo groupadd -f containerd
sudo groupadd -f drome
sudo usermod -a -G containerd,drome $USER
```

**Log out and log in again**, so that your user has the new groups:

```bash
exit
```

Connect again, then check:

```bash
id
```

Both names, `containerd` and `drome`, must be in the list.

## 3. Let the group `containerd` use containerd

Find the group's number:

```bash
getent group containerd | cut -d: -f3
```

Open containerd's configuration. If the file doesn't exist yet, create it first:

```bash
sudo mkdir -p /etc/containerd
test -f /etc/containerd/config.toml || containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo nano /etc/containerd/config.toml
```

Find the section `[grpc]` and set `gid` to the number you found. For example, if the number was
1002:

```toml
[grpc]
  gid = 1002
```

Make sure `[grpc]` is not commented, removing the `#` before it if there.

Save with Ctrl+O and Enter, and leave with Ctrl+X.

Then restart containerd and check that you can reach it without `sudo`:

```bash
sudo systemctl restart containerd
ctr version
```

`ctr version` must print a client and a server version. If it says "permission denied", you
have not logged in again since step 2, or the number is wrong.

## 4. Install drome

Download the release, check it, and unpack the two programs into `~/drome/bin`:

```bash
cd /tmp
curl -fLO https://github.com/juanpons/drome/releases/download/drome-v0.2.0/drome-0.2.0-x86_64-linux.tar.gz
curl -fLO https://github.com/juanpons/drome/releases/download/drome-v0.2.0/SHA256SUMS
sha256sum -c SHA256SUMS
mkdir -p ~/drome/bin
tar -xzf drome-0.2.0-x86_64-linux.tar.gz --strip-components=1 -C ~/drome/bin
ls ~/drome/bin
```

`sha256sum` must answer `OK`. `ls` must show `drome`, `agora` and `LICENSE`.

Add the folder to your `PATH`, so that you can type `drome`:

```bash
echo 'export PATH="$HOME/drome/bin:$PATH"' >> ~/.profile
export PATH="$HOME/drome/bin:$PATH"
```

### Build from source

Use this instead of the download if your system is older, or if you want to build it yourself.
You need [Rust](https://rustup.rs) and a C compiler (`sudo apt install -y build-essential`).

```bash
git clone https://github.com/juanpons/drome drome-src && cd drome-src/code
cargo build --release --locked -p drome -p agora
mkdir -p ~/drome/bin && cp target/release/drome target/release/agora ~/drome/bin/
```

## 5. Run drome as a service

This writes a systemd unit for your user and home folder, and starts it:

```bash
sudo tee /etc/systemd/system/drome.service > /dev/null <<EOF
[Unit]
Description=drome
Wants=network-online.target containerd.service
After=network-online.target containerd.service

[Service]
User=$USER
Group=drome
SupplementaryGroups=containerd
RuntimeDirectory=drome
RuntimeDirectoryMode=0750
ExecStart=$HOME/drome/bin/drome serve --state $HOME/drome/state --owner $USER
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now drome
```

What the options mean:

- `--state` is the folder where drome keeps everything: its database, the files its jobs
  produce, and its conversations. Back up this folder to back up drome.
- `--owner` names the one user who approves outside models and tools. Here that is you.

Other options, such as GPUs and KVM, are in [GPUs and virtual machines](Installation#declaring-gpus).

## 6. Check it

```bash
systemctl is-active drome
drome build
```

The first must answer `active`. The second prints one line of JSON that starts with drome's
version, like `{"agora":"0.2.0", ... "version":"0.2.0"}`. If you see it, drome is running and
your user can reach it.

If something is wrong, `journalctl -u drome -n 30` shows why drome stopped. The usual causes:

| What you see | What to do |
|---|---|
| `no agora binary beside drome` | `agora` is not in `~/drome/bin`. Repeat step 4. |
| `permission denied` on containerd's socket | Repeat step 3, and make sure you logged in again after step 2. |
| `drome build` says the socket is not there | The service is not running: `systemctl status drome`. |

## 7. Connect your assistant

Your assistant starts `drome mcp`, which speaks MCP (the protocol assistants use for tools) on
its standard input and output.

### The assistant runs on drome's host

Add drome to Claude Code:

```bash
claude mcp add drome -- ~/drome/bin/drome mcp
```

### The assistant runs on another computer

Claude Code reaches drome over ssh: each time a session starts, it runs `drome mcp` on drome's
host through your own ssh login. You need to be able to log in to the host with a key, without
typing a password. No key and no address are stored in Claude Code.

In the commands below, replace `drome-host` with your host's name or its entry in
`~/.ssh/config`.

First check the login. Run this on your computer:

```bash
ssh -o BatchMode=yes drome-host drome/bin/drome build
```

It must print the same JSON line as in step 6, without asking for anything. `BatchMode=yes`
makes ssh fail where it would otherwise ask a question, because Claude Code cannot answer one.

Then add drome to Claude Code. On Linux or macOS:

```bash
claude mcp add --scope user drome -- ssh -o BatchMode=yes drome-host drome/bin/drome mcp
```

On Windows, in PowerShell:

```powershell
claude mcp add --scope user drome '--' C:\Windows\System32\OpenSSH\ssh.exe -o BatchMode=yes drome-host drome/bin/drome mcp
```

`--scope user` makes drome available in all your projects. Without it, drome is added only for
the folder where you run the command.

Finally, check the connection:

```bash
claude mcp list
```

The line for `drome` must end with `Connected`.

Other clients (Codex, Claude Desktop, Cursor, VS Code) take the same command and arguments in
their own MCP settings. See [Reference](Installation#claude-desktop-cursor-vs-code-and-other-mcp-clients).

### Install the skills

drome serves **skills**: instructions that teach your assistant to use drome well. Start a new
session in your project and say:

> Install drome's skills.

The assistant writes them into your project (`.claude/skills/` for Claude Code,
`.agents/skills/` for Codex). You do this once per project, and again after an upgrade. Under
`~/.claude/skills/` they reach every project of yours, as a server connected for all of them does.

You are ready for [your first model and job](Your-first-model-and-job).

## Upgrading

A new version replaces the two programs. Your state folder stays as it is.

Download the new version and check it. drome keeps running meanwhile. Put the version you
want in the first line, for example 0.2.1:

```bash
V=0.2.1
cd /tmp
curl -fLO https://github.com/juanpons/drome/releases/download/drome-v$V/drome-$V-x86_64-linux.tar.gz
curl -fLO https://github.com/juanpons/drome/releases/download/drome-v$V/SHA256SUMS
sha256sum -c SHA256SUMS
```

`sha256sum` must answer `OK`. If it doesn't, stop here: nothing has changed yet.

Stop drome:

```bash
sudo systemctl stop drome
```

If you want to be able to go back, copy `~/drome/bin` and `~/drome/state` somewhere now, while
drome is stopped. You need both: a new version may change the database in the state folder,
and the older drome then refuses to open it. To go back, stop drome, put both copies in place
and start it.

Replace the two programs and start drome again, in the same terminal as the download:

```bash
tar -xzf /tmp/drome-$V-x86_64-linux.tar.gz --strip-components=1 -C ~/drome/bin
sudo systemctl start drome
sleep 3
drome build
```

`drome build` must print the new version. If it fails, `journalctl -u drome -n 30` shows why.

Then restart your assistant, and ask it to install drome's skills again. In the Claude desktop
app, quit the app and open it again: a new chat is not enough. The app keeps the `drome mcp`
connections it started before the upgrade, and a new chat reuses one, so it still sees the old
version's tools and behaviour. In Claude Code or Codex in a terminal, close the session and
start a new one.

## Uninstalling

This removes drome and everything it holds. **Your jobs, their results, your models' settings
and your secrets are deleted and cannot be recovered.** Copy `~/drome/state` first if you might
want them.

Stop and remove the service:

```bash
sudo systemctl disable --now drome
sudo rm /etc/systemd/system/drome.service
sudo systemctl daemon-reload
```

Remove what drome keeps in containerd. drome uses one namespace there, named `drome`, and
nothing else on your machine uses it:

```bash
for t in $(sudo ctr -n drome tasks ls -q); do sudo ctr -n drome tasks kill -s SIGKILL "$t"; done
for c in $(sudo ctr -n drome containers ls -q); do sudo ctr -n drome containers rm "$c"; done
for i in $(sudo ctr -n drome images ls -q); do sudo ctr -n drome images rm --sync "$i"; done
sudo ctr -n drome leases ls -q | xargs -r -n1 sudo ctr -n drome leases rm
for pass in 1 2 3 4 5 6 7 8 9 10; do
  left=$(sudo ctr -n drome snapshots ls | awk 'NR>1 {print $1}')
  [ -z "$left" ] && break
  for s in $left; do sudo ctr -n drome snapshots rm "$s" 2>/dev/null; done
done
sudo ctr namespaces rm drome
sudo ctr namespaces ls
```

Remove drome's files:

```bash
rm -rf ~/drome
```

And the `PATH` line that step 4 of the installation added to `~/.profile`:

```bash
sed -i '\|^export PATH="$HOME/drome/bin:$PATH"$|d' ~/.profile
```

Remove drome from your assistant, on the computer where it runs:

```bash
claude mcp remove drome
```

In another client (Codex, Claude Desktop, Cursor, VS Code), remove the entry `drome` from its
MCP settings.

And delete the skills it installed in your projects: the folders named `drome-*` under
`.claude/skills/` or `.agents/skills/`.

Remove the two groups, and give containerd's socket back to root:

```bash
sudo sed -i '/^\[grpc\]/,/^\[/ s/^\( *\)gid = .*/\1gid = 0/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo groupdel drome
sudo groupdel containerd
```

Skip this if you use these groups for something else. containerd itself stays installed.
