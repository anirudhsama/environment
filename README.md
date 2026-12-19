# environment

Dotfiles + devbox provisioning, [thdxr/environment](https://github.com/thdxr/environment)-style.

| | |
|---|---|
| `mise.toml` | shared provisioning: dotfiles and the convergence task |
| `mise.linux.toml` / `mise.macos.toml` | per-platform: packages, dotfiles, services, login shell |
| `.miserc.toml` | `auto_env`, which is what loads the two files above |
| `home/` | mirror of `~`, symlinked in by `[dotfiles]` |
| `home/.config/mise/config.toml` | global tools — runtimes and cross-machine CLIs |
| `scripts/` | the non-declarative convergence steps |
| `bootstrap/` | Arch devbox first-boot, root-only. Never run on the Mac |

## New machine

```sh
curl https://mise.run | sh
git clone https://github.com/<you>/environment ~/dev/environment
cd ~/dev/environment && mise trust . && mise bootstrap
```

On either platform, move existing Bash startup files aside before the first
bootstrap so mise can link the tracked versions:

```sh
for file in ~/.bashrc ~/.bash_profile; do
  if [ -f "$file" ] && [ ! -L "$file" ]; then
    mv "$file" "$file.pre-environment"
  fi
done
mise bootstrap
```

Keep machine-specific Bash additions in `~/.bashrc.local`. Bash always loads
mise shims. Fish activates mise only in a terminal (interactive with a TTY) and
uses shims otherwise, including macOS SSH sessions. T3 Code reads PATH from an
interactive login shell without a TTY and keeps it, so it gets shims, which
survive `mise upgrade`; that is what lets its Update run `mise upgrade`.
Child processes inherit PATH. An independently launched `bash -c` with a bare
environment reads neither Bash file; use `bash -lc` or `mise exec --` there.

Linux keeps Bash as the account login shell because VS Code and T3 Code Remote
SSH send a Bash bootstrap script through a non-interactive SSH session. The
tracked `.bash_profile` switches interactive terminal logins to fish, so SSH,
Mosh, and local TTY sessions still open in fish. macOS uses fish directly.

Install mise from `mise.run`, **not** brew or pacman — it's the only route that
enables `mise self-update`, and mise ships near-daily so every distro lags it.

`mise bootstrap` converges: re-run it after every pull. `--dry-run` to preview,
`mise bootstrap status` to inspect.

## Where software comes from

1. **OS package** (`[bootstrap.packages]`) when it exists and tracks upstream —
   on Arch that's nearly everything, and it brings completions and manpages.
2. **mise `[tools]`** when it isn't packaged, the distro lags, or it's npm-only.
3. **A vendor self-updater** only where lifecycle semantics require it: mise
   itself.

Claude and Codex use the same mise backends selected by Omarchy. OpenCode 2,
Grok, and Pi come from npm through mise, because Omarchy's OpenCode backend only
ships V1. Antigravity (`agy`) is Google's native release binary through mise,
with its self-updater off so mise owns upgrades. All of them are declared in the
tracked global mise config.

`update` on the devbox refreshes all three.

## Android and device pool

Every machine builds Android; only dev-mbp-14 runs devices.

| Machine | Android SDK | Simlock |
|---|---|---|
| M5 (`anirudhs-mbp-14`) | `scripts/android-sdk` | client |
| devbox | `scripts/android-sdk` | gateway, `https://devbox.<tailnet>.ts.net:8443` |
| `dev-mbp-14` | `scripts/android-sdk --device-host` | worker: iOS simulators and Android emulators |

- **Paths.** `ANDROID_HOME`, `ANDROID_SDK_ROOT` and `JAVA_HOME` are set in both
  `.bashrc` (for `bash -lc`) and `config.fish`, and `~/.androidrc` (linked per
  platform) points Android CLI at the same SDK with metrics off.
- **Android CLI** comes from mise. Bootstrap does not run `android init`: its
  skill would be written untracked into every agent's skill folder. Add it
  through the tracked skills instead if it's wanted.
- **Simlock** comes from mise, and mise runs it: the gateway as the
  `dev.mise.simlock-gateway` systemd unit (`mise.linux.toml`), the worker as
  the `dev.mise.simlock-worker` LaunchAgent from the `simlock-worker` machine
  module (`mise.simlock-worker.toml`), which only dev-mbp-14 selects. Manage
  them with `systemctl --user` / `launchctl`, not `simlock daemon
  start|stop|install`: those start a second, unmanaged daemon or install
  Simlock's own unit beside mise's. Settings are tracked; join tokens are
  secrets, so they are created and placed by hand once:

  ```sh
  # devbox
  mise bootstrap                 # gateway unit and settings, Tailscale Serve on :8443
  # The secret is printed once; the gateway keeps only its id and label.
  mkdir -p ~/.config/simlock/tokens
  token() { (umask 077; simlock --gateway token create --role "$1" --label "$2" | jq -r .secret > ~/.config/simlock/tokens/"$2"); }
  token worker dev-mbp-14
  for t3 in t3-m5 t3-devbox t3-dev-mbp-14; do token agent "$t3"; done   # one per T3 server
  systemctl --user restart dev.mise.simlock-gateway

  # dev-mbp-14 (stay logged in at the screen: the LaunchAgent needs a GUI session)
  echo 'env = ["simlock-worker"]' >> ~/.config/mise/miserc.local.toml
  mise bootstrap                 # worker settings, LaunchAgent (fails to start until the token is set)
  # The only setting not in the repo; Simlock refuses it before gateway.url is set
  simlock config set gateway.token slk_…
  launchctl kickstart -k gui/$(id -u)/dev.mise.simlock-worker
  ```

  **Settings** live in `home/.simlock/gateway/config.json` (gateway, merged
  from `mise.linux.toml`) and `home/.simlock/config.json` (worker, merged from
  `mise.simlock-worker.toml`). `mise bootstrap` merges each into Simlock's own
  config file as a dotfiles `merge` entry: mise owns those keys and leaves the
  rest, the worker's token included, alone. To change one, edit the repo file,
  run `mise bootstrap`, then restart that daemon; a `simlock config set` on an
  owned key is reverted by the next bootstrap. Why some values are set:

  - `capabilities.agent-device.command` points at the package's script,
    since mise's `.bin/agent-device` is a wrapper Simlock can't trace to its
    `package.json`. It goes through `~/.simlock/pinned-agent-device`, which
    the LaunchAgent points at the pinned install (`mise where`) on every
    start.
  - `capacity.config.ramBudget` charges 7 GiB per full iOS simulator and
    3.5 GiB per slim one (the sizes below). Simlock's default of 1.5 GiB let
    it admit far more devices than fit.
  - `update.check` is off on both because Simlock's npm lookup trips on mise's
    npm wrapper.
  - `ios.defaultMode` is `slim`. Simlock clones every iOS lease from a stored
    seed in `~/.simlock/devices/ios/sources`, and in slim mode writes
    simslim's launchd overrides into the clone before its first boot. A fresh
    iPhone 17 Pro on iOS 27 comes up at about 3.4 GB instead of 6.9 GB.
    `ios.slim.categories` leaves out `store` (push, StoreKit), `web`
    (universal links), `photos` and `pim`. Slim still breaks StoreKit
    (`icloud` and `other` stop the AMS and Wallet daemons it needs), widgets
    and Live Activities, and iCloud Keychain; lease with `--mode full` for
    those.

  **Upgrading.** The gateway and worker must run the same protocol, so bump
  `npm:simlock` in the global mise config, then on both machines run
  `mise bootstrap` and restart the daemon: `systemctl --user restart
  dev.mise.simlock-gateway` on the devbox, `launchctl kickstart -k
  gui/$(id -u)/dev.mise.simlock-worker` on dev-mbp-14. The units resolve
  the pinned simlock and agent-device with `mise where` when they start, so
  a bump takes effect at the restart, and an extra installed version changes
  nothing. Nothing restarts them on its own. A restart ends running leases.

  **agent-device follows T3.** Pin `npm:agent-device` to the version in T3
  Nightly's `apps/server/src/device/deviceToolVersions.json`, not the newest.
  Simlock and agent-device must speak the same daemon RPC protocol (3 since
  Simlock 0.9.0 and agent-device 0.21.40). Check with `curl -s -H
  "Authorization: Bearer $(cat ~/.config/simlock/tokens/t3-devbox)"
  http://127.0.0.1:4700/v1/agent-device/health` on the devbox: the proxy and
  its upstream should both report `"rpcProtocolVersion":3`.

  **Patched proxy.** agent-device 0.22 refuses artifact downloads
  (screenshots, recordings) without the lease id, and the
  `@agent-device/proxy` 0.21.43 that simlock 0.11.0 bundles drops it, so they
  fail with a 401 (callstackincubator/simlock#2282). The worker's install on
  dev-mbp-14 is patched by hand; the devbox gateway runs stock. In
  `~/.local/share/mise/installs/npm-simlock/0.11.0/node_modules/.mise/`,
  `@agent-device+proxy@0.21.43/node_modules/@agent-device/proxy` holds the
  0.22.4 package (it has no dependencies). The original is in
  `~/.simlock/proxy-0.21.43.bak`. Reinstalling simlock 0.11.0 drops the patch.
  The fix is merged upstream (#2381): bump `npm:simlock` to the first release
  after 0.11.0 and drop this paragraph.

  Token secrets live only in `~/.config/simlock/tokens/<label>` on the devbox
  and where they are used: the worker's `~/.simlock/config.json` and each T3
  server's settings. A lost or leaked token is replaced, not recovered:
  `simlock --gateway token list`, `token revoke <id>`, then create a new one.

  If the worker logs `Skipped Android driver: adb server unavailable`,
  something else holds Simlock's adb port (5038), often an adb server that
  surviving emulators restarted. Stop that listener and any leftover
  `qemu-system` emulators, then restart the worker.

  In T3: Settings → Labs → Simlock device hosts, then Settings → Devices → Add
  source → Simlock pool, with the gateway URL and that server's agent token.

## Rex

The devbox runs [Rex](https://www.superlogical.com/rex/docs/linux/installation)
from Superlogical's pacman repo, preview channel. `bootstrap-linux` adds the
repo and its key, installs `rex` once (`update` upgrades it with the system),
and runs `rex server install`, which enables the package's `rex.socket` user
unit. With linger on, the personal server starts at boot or on first use and
keeps running while logged out. Package upgrades don't restart it; it picks up
a new version at the next reboot or `systemctl --user restart rex.service`.

Clients connect over SSH: `ssh://ani@devbox` on the Mac (Add Remote Host…, or
`rex -S ssh://ani@devbox ls`) and `ssh://ani@devbox.<tailnet>.ts.net` on
iPhone/iPad, whose own SSH client doesn't read `~/.ssh/config`. Tailscale SSH
answers port 22 on the tailnet, so access follows the tailnet SSH policy, not
`authorized_keys`; that policy should `accept` your own devices, because a
`check` re-auth prompt stalls Rex reconnects. dev-mbp-14 is reached through its
Rex app's built-in Tailscale instead.

On the Mac, `rex` ships only inside the app bundle; `config.fish` and
`.bashrc` put it on PATH. `bootstrap-common` runs `rex skill setup` on both
machines: the Rex skill for Claude Code, Codex, OpenCode, and Pi, plus
session-start hooks for Claude Code and Codex (Codex asks you to approve its
hook once, with `/hooks`). Agents started outside Rex still get the skill.

## TailRemote

dev-mbp-14 is driven remotely with [TailRemote](https://github.com/LewisOrton/tailremote),
a browser remote desktop host served on `https://dev-mbp-14.<tailnet>.ts.net:7443`.
Its machine module (`mise.tailremote.toml`) installs a pinned release into
`/Applications` with `scripts/tailremote-install`, which checks the SHA-256 and
the Developer ID team before replacing anything. Select it with
`env = ["simlock-worker", "tailremote"]` in `miserc.local.toml`.

- **Upgrading.** Bump the three pins in the script and re-run `mise bootstrap`.
  Ignore the in-app Update button: its manifest is uploaded by hand and the
  checksum comes from that same manifest. Replacing the app ends open sessions.
- **Access.** TailRemote gives full control to any tailnet peer that can reach
  `:7443`, with no user check or approval prompt, so the tailnet policy is the
  only gate. It must not reach shared-in users or tagged nodes.
- **First install** needs Screen Recording and Accessibility granted on the Mac
  (the app's Grant buttons open the panes). Remote Unlock is on: a root
  LaunchDaemon (`com.reddawn.tailremote.daemon`, approved under Login Items)
  that injects input at the lock screen. It runs from the app bundle, so after
  an upgrade check that unlocking still works.
- **Lid closed.** The built-in panel is broken. `SleepDisabled` is already on, so
  a closed lid doesn't sleep the Mac; a virtual display keeps a screen to share
  (`tailremote display add --width 1920 --height 1080 --hidpi`, recreated at
  every launch). FileVault's pre-boot unlock still needs someone at the Mac.

## AWS and Ravion

Bootstrap installs `aws` (pacman / brew) and `ravion` (mise). Sign-in is by
hand, once per machine. `~/.aws/config` holds no secrets, only the SSO portal,
account IDs and role names, but this repo is public, so it stays out:

```sh
# First machine: create the default profile. After that, copy ~/.aws/config over.
aws configure sso --profile default
aws sso login                  # --use-device-code on the devbox; repeat when it expires
aws sts get-caller-identity    # confirm the account

ravion login                   # prints a URL and code, so it works over SSH
ravion switch                  # only with more than one organization
```

`default` is the development account. Production is always an explicit
`--profile`. Ravion reaches AWS through a role in each connected account, not
through these profiles.

## Machine-local files (never committed)

| File | Holds |
|---|---|
| `~/.config/fish/local.fish` | secrets & host-specific fish (psql connection functions on the Mac) |
| `~/.gitconfig.local` | commit signing program, `commit.gpgsign`, maintenance repos |
| `~/.claude/settings.local.json` | machine-local Claude Code settings |
| `~/.codex/config.toml` | Codex rewrites this at runtime; seed from `home/.codex/config.toml.example` |
| `~/.codex/auth.json`, `~/.local/share/atuin/key` | credentials — back up via 1Password, not git |
| `~/.aws/config` | AWS SSO profiles: no secrets, but account IDs and the portal URL |
| `~/.aws/credentials` | static AWS keys for the profiles that don't use SSO |
| `~/.config/ravion/auth.json` | Ravion login |
| `~/.config/opencode/serve.env` | devbox OpenCode server password; `bootstrap-linux` generates it if missing |
| `~/.simlock/` | Simlock state, config and tokens; the worker's join token sits in `config.json` |
| `~/.config/mise/miserc.local.toml` | this machine's mise modules (`env = ["simlock-worker", "tailremote"]` on dev-mbp-14) |

## Notes

- `mode = "symlink-each"` creates real directories and symlinks each file
  individually, so runtime state (claude sessions, `fish_variables`, lazy
  plugins) lands beside the tracked configs rather than inside the repo.
- `~/.agents/skills` is a whole-directory `symlink` instead: Codex rejects
  skills whose `SKILL.md` is a file symlink. The dir link keeps skill files
  real; `~/.agents` itself stays a real directory for untracked state.
- `auto_env` must live in `.miserc.toml`. mise picks its config files before
  reading settings out of them, so setting it under `[settings]` is silently
  ignored. It becomes the default in mise 2027.6.0.
- `= "latest"` means "newest at install time", not "always newest" — an
  installed version satisfies it. `mise upgrade` is what moves tools forward.
  The coding agents, eas-cli, vercel, agent-browser, browse and hunk are the exception:
  they set `auto_update`, and the `mise-tool-update` service upgrades them in
  the background once a day. While
  it runs, launches never update in the foreground. `mise bootstrap services
  status` shows it; `mise doctor` shows the last failed update.
- The devbox OpenCode server (`dev.mise.opencode.service`) listens on the
  Tailscale address at port 4096 as the shared background service
  (`serve --service`), so `opencode pair` and the apps' pairing codes work.
  OpenCode 2 can't run without a password and invents a new one on first
  start, so the unit copies a fixed one from `serve.env` into the service
  config before each start. Manual clients use username `opencode` and that
  password.
- browse (the Chrome extension's MCP server) runs on every machine. On Macs,
  the relay listens on `127.0.0.1` and drives that Mac's own Chrome. On the
  devbox, `mise.linux.toml` sets `~/.config/browse/config.json` to
  `{"hostname": "0.0.0.0"}` so the relay accepts connections over Tailscale
  (`devbox.<tailnet>.ts.net:19988`) from a dedicated Chrome profile on
  `dev-mbp-14`. Because one browse extension connects to one relay,
  `dev-mbp-14` keeps two Chrome profiles (both running the Executor Browse
  extension so M5's `work` logins stay synced into them): its primary profile
  paired to `dev-mbp-14`'s local relay, and a `Devbox` profile paired to the
  devbox's relay. Each profile pairs once by hand: `browse pair`, then enter
  the code under the extension's Options → Pairing code (and the devbox
  Tailscale address for the `Devbox` profile). Restart agents after the first
  `mise bootstrap` so they load the MCP server.
- Executor Browse (`sq`, pinned in the global mise config) runs as
  `dev.mise.executor-browse` (launchd / systemd) purely for background login
  sync — agents drive Chrome through `browse`, not `executor-browse` MCP. The
  M5 Chrome's Work profile carries the extension and syncs its logins as
  Identity `work` over iroh; `dev-mbp-14` loads the extension into both of its
  Chrome profiles so agents using `browse` (locally and from the devbox) get
  those synced logins. Other Chrome profiles stay unlinked. The data dir is
  `~/.squishy`. Manual steps, once per machine:

  ```sh
  # M5 and dev-mbp-14 Chrome profiles: unzip
  # https://executor.sh/browse/executor-browse.zip somewhere permanent
  # (e.g. ~/.local/share/executor-browse/extension), then in Chrome:
  # chrome://extensions → Developer mode → Load unpacked, pick Identity Work,
  # Enable Sync.

  # dev-mbp-14 / devbox, after mise bootstrap: pair from the M5 without the
  # code touching history or chat, then check `sq peers` on both ends
  sq pair --share work | ssh <host> 'bash -lc "sq join"'

  # every machine, once Work exists there: make it the default Identity
  sq identities default work
  ```

  On a version bump, bump every machine together, then restart the daemon
  (`launchctl kickstart -k gui/$(id -u)/dev.mise.executor-browse` or
  `systemctl --user restart dev.mise.executor-browse`). Don't use `sq install`
  / `sq start` / `sq update`: they manage a second copy in `~/.local/bin/sq`.
- The DevboxDrop LaunchAgent stays a hand-written plist: it's `WatchPaths`
  driven and mise's launchd schema has no `WatchPaths`/`ThrottleInterval`.
- Lean reference clones live in `~/code/references` (effect, opencode, t3code),
  maintained by `sync-reference-repos`. Bootstrap populates them; a daily
  systemd timer (Linux) / launchd agent (macOS) refreshes them. Not
  `[bootstrap.repos]` — mise can't do `--depth 1`.
- Fish plugins are fisher-managed and untracked; `fish_plugins` is the lockfile.
  Neovim restores from `lazy-lock.json` on first launch.
- macOS Homebrew packages are a curated counterpart to the Arch package set;
  Apple-provided and Linux-only tools are intentionally omitted.
