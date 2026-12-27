# Machines: inventory and update commands

Run after both forks are pushed (SKILL.md steps 1–13). The npm, release and `origin/main` versions the other machines pull must already be final.

## Inventory

| Component | yoryo-linux (this PC) | omarchy (laptop, no fish) | yoryo-server (Debian 13, headless, phone host) |
| --- | --- | --- | --- |
| Gentle Shell fork (`gsm`, `~/apps/gentle-shell`) | yes, the sync happens here | yes, pulls `origin/main` | no |
| Stable Gentle Shell (`gentle-shell`) | bundled (`~/.gentle-shell`) | npm `gentle-pi` (`--prefix ~/.local`) | bundled (`~/.gentle-shell`) |
| GPUI desktop app | built from `~/apps/gentle-shell-gpui` | probe it, see below | no |
| `gentle-shell-server` | built from the checkout, `--tailnet --web`, not host | release, `--tailnet` only, not host | release, `--tailnet --web`, **host** |
| `gentle-ai`, `gga` | yes | yes | no |
| `engram` | yes | yes | yes, plus the core pinned by the bundled Shell |

The inventory can drift: probe with `command -v` before each update. Skip a component that is absent; never install a new one. Reach the others with `ssh -o BatchMode=yes -o ConnectTimeout=8 <host>`. Non-interactive SSH lacks the user's PATH: prefix remote commands with `export PATH=$HOME/.local/bin:$HOME/.gentle-shell/bin:$PATH;`.

Record every version before and after.

## gentle-ai, engram, gga (yoryo-linux and omarchy)

1. `gentle-ai update </dev/null` only checks. If everything is `[ok]`, skip to the next section.
2. `gentle-ai upgrade </dev/null` updates the binaries (gentle-ai, engram, gga).
3. `gentle-ai sync </dev/null` refreshes the agent configs. If it preserves files of unverifiable ownership, report them; do not delete them.
4. Read back `gentle-ai version` and `engram version`. If gentle-ai did not change, follow the hint printed by `gentle-ai update`.

## Stable Gentle Shell

- Bundled (yoryo-linux, yoryo-server): `gentle-shell upgrade </dev/null` (Shell), then `gentle-shell update </dev/null` (Pi), then `gentle-shell update --extensions </dev/null`. Undo a bad Shell version with `gentle-shell upgrade --rollback`.
- omarchy (npm): `npm install -g --prefix ~/.local gentle-pi@latest --allow-scripts=gentle-pi`, then `gentle-shell update --extensions </dev/null`. `gentle-shell update` refuses there ("ownership listing failed"): expected, Pi comes with the package. If npm blocked the install scripts, run `node scripts/install-gentle-ai.mjs` inside the installed `gentle-pi`.
- Read back `gentle-shell --version </dev/null`.

## omarchy

1. Fork: in `~/apps/gentle-shell`, require a clean `main`, then `git fetch origin && git merge --ff-only origin/main`, then `timeout 300 npx -y pnpm@11.1.1 install --frozen-lockfile </dev/null`. If Pi's version does not match yoryo-linux, move `node_modules/.pnpm-workspace-state-v1.json` aside and install again. Never merge upstream or push from here.
2. `gsm update --extensions </dev/null`, `gsm update --models </dev/null`, `gsm --version </dev/null` (`gsm` is a bash script in `~/.local/bin`).
3. gentle-ai, engram, gga and the stable Shell, as above.
4. GPUI desktop app, only if present. A checkout in `~/apps/gentle-shell-gpui`: clean `main`, `git merge --ff-only origin/main`, `cargo build --release --locked`. A release install updates from inside the app: report that the user has to click **Update**.
5. Server: `curl -fsSL https://raw.githubusercontent.com/Gentleman-Programming/gentle-shell-gpui/main/packaging/server/install.sh | sh && ~/.local/bin/gentle-shell-server install --tailnet`. No `--web`: it is not the host. The systemd drop-in `gentle-shell-server.service.d/gsm.conf` makes its sessions launch the fork; check it is still there.

## yoryo-server

1. Stable Shell, as above.
2. engram has no updater there. `~/.local/bin/engram` is the same static x86-64 binary as on yoryo-linux: when the versions differ, back up the remote one as `engram.bak-<old-version>`, `scp` the new one to `~/.local/bin/engram.new`, compare `sha256sum`, then `mv` it into place (a rename, so a running process does not cause "text file busy"). Never touch `~/.gentle-shell/runtime/engram-*`: the bundled Shell pins that core.
3. Server: `ssh yoryo-server 'curl -fsSL https://raw.githubusercontent.com/Gentleman-Programming/gentle-shell-gpui/main/packaging/server/install.sh | sh && ~/.local/bin/gentle-shell-server install --tailnet --web'`. Never copy yoryo-linux's build there: it links glibc 2.44 and Debian has 2.41. `install` restarts the server; its sessions come back restored, and the phone access path, the machine list and `tailscale serve` stay as they were. The PWA is `https://yoryo-server.tail44c758.ts.net/`.
4. Never put a bare hostname for yoryo-server in the host's machine list: Debian maps its own hostname to `127.0.1.1` in `/etc/hosts`, so the host can't recognize its own entry and the phone shows a duplicate "Not reachable" yoryo-server. The entry's `host` is `yoryo-server.tail44c758.ts.net` (fingerprint `tailscale://yoryo-server:47471`).

## yoryo-linux: last, it restarts this session

1. gentle-ai, engram, gga and the stable Shell, as above.
2. The unit runs `~/apps/gentle-shell-gpui/target/release/gentle-shell-server run --tailnet=47471 --web=47472`. The rebuild replaced the binary, but it only takes effect after a restart.
3. Finish the final check and send the report first. The restart stops this machine's agents, this session included, and they come back restored. Launch it detached:
   `setsid nohup sh -c 'sleep 20; systemctl --user restart gentle-shell-server' >/tmp/gss-restart.log 2>&1 </dev/null &`
4. The desktop app (`~/.local/bin/gentle-shell-gpui-main`) runs the rebuilt `gentle-shell-gpui`. Never kill an open app: tell the user to close and reopen it.

## Final check

- `gentle-shell-server version` and `status` on the three machines (from `target/release` on yoryo-linux, `~/.local/bin` on the others). The versions must match (yoryo-linux keeps running the old one until its scheduled restart: compare the binary's `version`); `phone access: serving` only on yoryo-server, `not serving` on the others.
- `gentle-ai`, `engram`, `gsm` and stable Shell versions match wherever the component exists. Explain every difference.
