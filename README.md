# Dotfiles

Deploy Bash and tmux settings on a Linux VM from the repository directory:

```bash
./deploy.sh bash tmux
```

The `default` target deploys Bash, Git, Vim, and tmux. Deploying either `bash`
or `tmux` also installs `~/.local/bin/refresh-forwarded-agent`. The helper requires Bash,
OpenSSH's `ssh-add`, and standard system utilities on Linux or macOS. Agent
checks have a three-second deadline without requiring GNU `timeout`.

## Forwarded SSH agent

Connect to the VM with SSH agent forwarding enabled. Interactive Bash shells
and shells inside tmux use `~/.ssh/forwarded-agent.sock`. Bash saves the incoming
socket in `FORWARDED_SSH_AUTH_SOCK` so tmux can refresh the symlink on session
creation, attachment, and switching. A standalone non-interactive Bash command
prefers its own forwarded socket and falls back to a working shared link.

The helper checks that the socket belongs to the current user and that
`ssh-add -l` succeeds before replacing the link atomically. The tmux hooks use
`--optional` to skip an unavailable agent quietly.

Open a fresh SSH connection with agent forwarding after deploying the update.
In a shell with a working forwarded socket, run `source ~/.bashrc` to load the
new shell setup.

If a tmux server is already running, load just the new hooks:

```bash
tmux source-file ~/.tmux/forwarded-agent.conf
```

Processes started with the stable path follow subsequent socket changes. A
process started with an old `/tmp/ssh-...` path must be restarted after updating
its parent shell. Agent access requires a live forwarded SSH connection.
