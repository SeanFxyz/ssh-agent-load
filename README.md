# ssh-agent-load

Start or reuse an `ssh-agent` and load every private key in `~/.ssh` — with a
stable socket so the same agent can be reused across login sessions.

Most setups either start a fresh agent per shell (keys must be re-added) or
need a pile of `eval $(ssh-agent)` boilerplate. This script keeps one agent
alive on a fixed socket, so every new shell only needs:

```sh
export SSH_AUTH_SOCK="$HOME/.ssh/agent/ssh-agent.sock"
```

## Features

- Reuses a running agent; only starts one on the stable socket when needed.
- Loads **all** private keys in `~/.ssh` (not just one hard-coded key).
- Skips keys whose fingerprint is already loaded, so re-running is a no-op.
- Handles duplicate key files: identical keys are never added twice.
- Detects passphrase-protected keys and prompts only when a terminal exists.
- Tries each passphrase against every still-locked key, so keys that share a
  passphrase only need it entered once.
- Passphrases are passed to `ssh-add` through the environment, never written
  to a file.
- POSIX `sh`; no bashisms. Works on Linux, macOS, the BSDs, and Termux.

## Requirements

- POSIX `sh`
- OpenSSH 8.4+ (for `SSH_ASKPASS_REQUIRE=force`, used to unlock encrypted
  keys without writing the passphrase to a file)
- `awk` (present on all common systems)

## Install

```sh
git clone https://github.com/SeanFxyz/ssh-agent-load.git
cd ssh-agent-load
install -m 755 ssh-agent-load ~/.local/bin/
```

Make sure `~/.local/bin` is on your `PATH`. On Termux:

```sh
pkg install openssh
install -m 755 ssh-agent-load "$PREFIX/bin/"
```

## Usage

```sh
ssh-agent-load
```

Example output:

```
already loaded: id_ed25519
needs passphrase (skipped): id_rsa_work
  run: ssh-add /home/you/.ssh/id_rsa_work
ssh-agent ready: /home/you/.ssh/agent/ssh-agent.sock (0 added, 1 already loaded)
```

Add this to `~/.zshrc`, `~/.bashrc`, or `~/.profile` so new shells and other
programs (git, ssh) use the same agent:

```sh
# Start once per boot/session; safe to run repeatedly.
[ -S "$HOME/.ssh/agent/ssh-agent.sock" ] || ssh-agent-load >/dev/null
export SSH_AUTH_SOCK="$HOME/.ssh/agent/ssh-agent.sock"
```

Run it from an interactive terminal the first time if any key is
passphrase-protected; the script prompts on the terminal for each distinct
passphrase.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `SSH_AGENT_SOCK` | `~/.ssh/agent/ssh-agent.sock` | Agent socket path |
| `SSH_KEY_DIR` | `~/.ssh` | Directory scanned for keys |

Non-key files are ignored: `*.pub`, `config`, `known_hosts`, `known_hosts.old`,
`authorized_keys`, `rc`.

## How it works

1. `ssh-add -l` reports whether the socket has a live agent (`0`), is empty
   (`1`), or has no agent (`2`).
2. If there is no agent, a stale socket is removed and `ssh-agent -a <socket>`
   starts a new one.
3. Each private key's fingerprint is compared against loaded identities; only
   missing keys are passed to `ssh-add`.
4. Encrypted keys are detected with `ssh-keygen -y -P ''` and are skipped with
   a hint when no terminal is available. With a terminal, each passphrase is
   tried against every remaining encrypted key, so a shared passphrase is only
   entered once. To add an encrypted key, the script re-executes itself as
   `ssh-add`'s askpass helper, printing the passphrase that was passed through
   the environment — so it never touches a file.

## License

MIT — see [LICENSE](LICENSE).
