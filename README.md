# humanikd

The downloadable **device daemon** for HumanikOS. It runs on a machine you own,
dials out to the HumanikOS gateway, and serves work locally — a local model
(Ollama) or a local Claude Code agent. Billed as `byok` ($0 platform credits):
you bring the compute.

The **private key never leaves your machine.** The daemon generates an Ed25519
keypair at enrollment and sends only the public half.

An agent running here can also use the tools of the office it works for (its
contacts, calendars, files and integrations). Those tools run in the office, with
the office's credentials; this machine only sees each result. See
[Office tools on your machine](docs/office-tools.md).

> This repository holds the **released binaries + installer only.** The source is
> maintained privately; these are the signed, runnable artifacts.

The HumanikOS docs cover installing, what humanikd and the desktop app are, and how
work reaches your machine: [docs.humanik.io/docs/devices](https://docs.humanik.io/docs/devices/install).

## Install

**macOS / Linux**

```bash
curl -fsSL https://app.humanik.io/install.sh | sh
humanikd setup   # guided first-run — START HERE
```

Installs to `/usr/local/bin`. A new Mac has no such folder yet; the installer creates
it. Creating or writing to it needs your password, so run the command in a terminal,
and paste it as one line (`curl: (2) no URL specified` means it was split in two).
`app.humanik.io/install.sh` redirects to this repo's latest `install.sh`; the GitHub
address (`https://github.com/humanikio/humanikd-dist/releases/latest/download/install.sh`)
works too.

**Windows** — use PowerShell. (The line above cannot work here: PowerShell
aliases `curl` to `Invoke-WebRequest`, which rejects `-fsSL`.)

```powershell
irm https://app.humanik.io/install.ps1 | iex
humanikd setup   # guided first-run — START HERE
```

Installs to `%LOCALAPPDATA%\Programs\humanikd` and adds it to your PATH — **no
admin needed**. The installer updates the window you ran it in, so `humanikd
setup` works immediately; other open windows won't see it until you reopen them,
because Windows reads PATH when a shell starts.

On macOS and Windows the same command also installs the **Humanik OS app**, the
desktop window for your chats, this machine and notifications, and opens it. It
goes in `/Applications` on macOS and `%LOCALAPPDATA%\Programs\Humanik OS` on
Windows. Add `HUMANIKD_NO_APP=1` to skip it. See
[The Humanik OS app](docs/desktop-app.md).

`setup` walks the steps in order and stops at the first real blocker. It never
installs third-party software (it prints the command) and never touches
credentials. Its last step offers to install the auto-start service for you.

Then check it and let the auto-start service run it **in the background**:

```bash
humanikd verify           # is the backend serveable?
humanikd service install  # run it as a background daemon (setup offers this too)
```

> `humanikd serve` also exists, but it runs in the **foreground** and blocks the
> terminal — it's for a quick test/debug, not how you run it day to day. The
> service (below) is the real daemon: no terminal, starts at login.

## Sign in to Claude once (agent devices)

If this machine runs the **Claude Code agent**, sign in a single time:

```bash
claude    # log in when prompted
```

That's all — you're set until the token expires and Claude asks you to sign in
again. Skip it and jobs fail with `authentication_failed`.

**Your connectors follow the Claude account, not the machine.** `claude.ai`
connectors (Gmail, Drive, Calendar) disappear if you sign into a different
account. Run `humanikd verify` after any account change. Connecting a server is
not the same as allowing it: `allowed_tools` decides what the agent may call. See
[Security](docs/security.md).

## Run it as a background daemon (recommended)

This is how you actually run humanikd — **no terminal to keep open.** `humanikd
setup` offers it at the end; you can also do it directly. `install` picks the
right kind for your device:

```bash
# Agent device (macOS / Windows) — runs as YOU, no sudo or admin:
humanikd service install
# Local-model device — system service:
sudo humanikd service install

humanikd service status
```

It runs in the background, starts when you log in, and restarts after the machine
wakes or the process exits.

**Why agent devices run as you, not as a system service.** Claude Code's
credentials belong to your account — the macOS login keychain, or your Windows
user profile — and on Windows your device's enrollment key is encrypted against
your account as well. A service running as root or LocalSystem cannot read any of
it, so it would start and immediately exit. On macOS that means a LaunchAgent; on
Windows, a logon task. Both install with the plain command above.

The consequence is the same on both: **it runs while you are logged in.** Logging
out stops it. There is no version that runs logged-out without storing your
password, and it would have nothing to work with if it did.

> **Windows, upgrading from v0.1.9 or earlier:** those builds registered a system
> service that could never start. Remove it once, from an elevated prompt:
> `sc.exe delete humanikd` — then `humanikd service install` as normal.

## Two roles — pick one per machine

| | Local model | Claude Code agent |
|---|---|---|
| Serves | completions from Ollama (or compatible) | an agent turn from the Claude Code CLI |
| Needs | `ollama serve` running | `claude` installed **and signed in** |
| Config | `backend.ollama` | `backend.claude_agent.enabled: true` |
| Auto-start | `sudo humanikd service install` | `humanikd service install` (no sudo — LaunchAgent) |

## Verify a download (recommended)

Every file (humanikd and the Humanik OS app) has a `.sha256` and a cosign bundle,
`.sigstore.json` (keyless, Sigstore). The installers check the `.sha256` for you and
refuse a file that does not match. To check by hand:

```bash
sha256sum -c humanikd-<os>-<arch>.sha256
cosign verify-blob humanikd-<os>-<arch> \
  --bundle humanikd-<os>-<arch>.sigstore.json \
  --certificate-identity-regexp '^https://github.com/humanikio/humanikd/\.github/workflows/release\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The cosign check proves the file was built by our release workflow and not changed
since.

## Manual download

If you'd rather not pipe to a shell, grab the binary for your platform from the
[latest release](../../releases/latest), `chmod +x` it, and put it on your `PATH`.

Targets: `humanikd-darwin-arm64`, `humanikd-darwin-amd64`, `humanikd-linux-amd64`,
`humanikd-linux-arm64`, `humanikd-windows-amd64.exe`.

## Config & commands

`humanikd setup` writes `~/.humanikd/config.yaml` for you. Common commands:

| Command | Does |
|---|---|
| `humanikd setup` | Guided first run |
| `humanikd enroll --code <CODE>` | Pair this machine (get the code in the console) |
| `humanikd service <install\|start\|stop\|status>` | **Run as a background daemon** (recommended; also on boot) |
| `humanikd serve` | Run in the **foreground** — a quick test; blocks the terminal |
| `humanikd verify` | Check the backend is serveable (+ service state) |
| `humanikd status` | Config, backend, enrollment, **version** |
| `humanikd version` | Print the installed version |
| `humanikd upgrade` | Check for a newer release |

## Learn more

| Page | What it covers |
|---|---|
| [How humanikd works](docs/how-it-works.md) | The outbound connection, how work arrives, sleep and reconnecting |
| [Models, frameworks and agents](docs/models-and-frameworks.md) | The kinds of program that do the work here, and which one this computer serves |
| [Claude Code](docs/claude-code.md) | Which setup jobs use, the account, connectors and MCP servers, the browser, and the exact command humanikd starts for each job |
| [Ollama](docs/ollama.md) | Where Ollama is, which models are offered, and what humanikd does and does not do with it |
| [OpenClaw](docs/openclaw.md) | The OpenClaw gateway service, Docker, and shared folders |
| [Office tools on your machine](docs/office-tools.md) | How an agent here uses the office's tools without holding their credentials |
| [Security](docs/security.md) | The tool limit, your key, connectors, the browser |
| [Files and logs](docs/files-and-logs.md) | Everything under `~/.humanikd`, and files a turn brings with it |
| [The Humanik OS app](docs/desktop-app.md) | Installing the desktop app, open at login, updating and uninstalling |
| [Notifications](docs/notifications.md) | What notifies, how they group, turning them on |
| [Troubleshooting](docs/troubleshooting.md) | Messages that point somewhere other than the cause |

Everything humanikd writes lives under `~/.humanikd/`. **Back up
`identity.json`**: it is this machine's enrollment key and cannot be reissued.
`~/.humanikd/serve.log` is the first place to look when something is wrong.

## What's new in v0.1.46

**Keep this link working now really repairs the link.** In v0.1.45 the repair was set up but never
ran during a job: Chrome reports "not connected" as an error, and humanikd only listened for answers
that were not errors. Now, with Keep this link working on, a job that finds this computer's Chrome
not connected gets Chrome opened, checked and linked, and carries on.

## What's new in v0.1.45

**A browser job is no longer stopped for naming the wrong Chrome, and the link can repair itself.**
When a job asked for a browser that is not this computer's linked Chrome, humanikd stopped the whole
job, even though its browser guard had already refused the request and named the right browser. Now
the job is told the right browser and goes on; it is stopped only if another browser was really
selected.

When you link this computer's Chrome, the app now asks whether humanikd may **keep this link
working**. With that on, when a job finds this computer's Chrome not connected (Chrome is closed, or
the extension got a new id after a reinstall), humanikd opens Chrome on this computer, checks which
browser opens a page on this computer's own address (127.0.0.1), links that one in place of the old
one, and tells the job the new id. It never links a browser that fails the check, so Chrome on your
other computers is never used. Turn it off with the switch on the Browser card, or
`humanikd chrome repair off`; `humanikd chrome link --repair` turns it on from the command line.
Links made before this version have it off until you turn it on.

## What's new in v0.1.44

**The two hour agent limit now reaches every machine, however it was updated.** v0.1.43 changed an
old `request_timeout: 30m` to `2h` only when it was installed with the install command or by a
v0.1.43 app. Updating from the v0.1.42 app skipped it. Now humanikd makes the change itself the first
time it starts: exactly `30m` under `claude_agent` or `openclaw` becomes `2h`, and the old file is
kept as `config.yaml.before-0.1.43`. That copy also means it is done: if you set 30m again yourself
later, it is kept. Any other value, and the Ollama limit, are never touched.

## What's new in v0.1.43

**New setups get two hours per agent turn, and a run says when this machine stopped it.** The
setup wizard used to write `request_timeout: 30m`, which overrides the two hour default, so long
runs stopped at exactly thirty minutes. It now writes `2h`. When this machine's limit ends a run,
the run now says so ("stopped by this machine's run time limit") and where to raise it, instead
of a bare "context deadline exceeded".

**Updating with the install command fixes machines set up before it.** It changes
`request_timeout: 30m` to `2h` under `claude_agent` and `openclaw` in `~/.humanikd/config.yaml`,
keeps the old file as `config.yaml.before-0.1.43`, and restarts on the new value. Any other value you
set is kept, and the Ollama limit is not touched. Updating from the v0.1.42 Humanik app missed this
step; v0.1.44 fixes that.

## What's new in v0.1.42

**humanikd proves which Chrome is on this computer.** Browsers belong to your Claude
account, and the list Chrome gives only says which browsers have this computer's operating
system. With one Claude account on two Macs, both looked like Chrome profiles on this
computer, and linking could pick the other Mac. Now, when you link, humanikd has each of
those browsers open a page that only this computer can serve (an address on `127.0.0.1`,
with a one-time code). The one that opens it is linked and shows **Verified**. A tab opens
for a moment in each of those browsers, including on your other computers, and closes again.
Your other computers are never removed from your Claude account; they are only not offered
here.

If the check cannot run, for example because your Chrome blocks `127.0.0.1`, humanikd links
from the list alone, as before, and the link shows **Not verified**. Jobs use it the same way.

humanikd checks the link again when it starts and when it reconnects, at most every 10
minutes, and when you press **Check** (`humanikd chrome verify`). If a check shows the linked
browser is on another computer, browser jobs here are refused until you link again. **Name
it in Chrome** (`humanikd chrome name`) opens Chrome's own Connect screen so you can name the
linked browser. How it works: [Connecting this computer's Chrome](https://docs.humanik.io/docs/devices/frameworks/claude-code/browser-connection).

## What's new in v0.1.41

**Claude Code jobs get the Humanik skill guides.** When a job brings Humanik's tools, it can
now also bring the skills that go with them: a short list of the skills the agent may use,
and each skill's full instructions. Claude Code on this computer sees the list in its
instructions and can read each skill as an MCP resource of the `hos` server
(`hos://skills/{name}`), the same way an agent in the cloud does. The texts come with the
job and are read from memory: they name no file or address on this computer and give the
agent no new access. Reading a resource uses Claude Code's `ReadMcpResourceTool`, which is
allowed under **Everything** or when you add it in **Machine › Access**; without it the
agent still sees the list and loads a skill through Humanik's tools. Older versions of
humanikd ignore the skills and run jobs as before.

## What's new in v0.1.37

**Browser jobs are not stopped when they select this computer's Chrome.** Claude Code's
safety check could refuse a job's select of the linked Chrome, because nobody in the chat
had asked for it, and the job then could not use the browser. You chose that browser when
you linked it, so humanikd now approves that one select. It approves nothing else: what a
job does on a web page is checked by Claude Code as before.

## What's new in v0.1.36

**Computers with more than one Chrome profile can link.** When several Chrome profiles on
this computer are signed in to the Claude extension, linking used to stop and ask you to
sign the extension out of all but one. Now the app lists the profiles and you choose the
one jobs should use, with **Use this profile**. In a terminal, run
`humanikd chrome link --pick`. Each row shows when that profile connected, since Chrome
does not say the profile's name. Only profiles on this computer can be chosen.

## What's new in v0.1.35

**Browser jobs use only this computer's Chrome, checked before every action.** Chrome
remembers the browser picked last on your Claude account, and a browser action that did
not choose a browser went to that one, even on another computer. humanikd now checks
every browser action before it runs: a job must first select this computer's linked
Chrome, and until it does, every other browser action is refused. Listing and switching
browsers are always refused, and so are browser actions before this computer's Chrome is
linked. A linked job no longer asks you which browser to use.

**Browser events in the log.** Which browser each job selected, and each refused action,
are in `serve.log`. Every link attempt, and why one failed, is in `chrome-link.log`. Both
are on This machine › Logs under the new Browser filter.

**Run mode.** This machine › Agent is now **Run mode**: the one program humanikd hands
every job to. On Frameworks and Models, the program this computer does not run is
greyed, still opens so you can set it up, and each page has a **Change run mode**
button.

**The installer keeps a pinned version.** When it stops because there is no terminal
for your password, the command it tells you to run now keeps `HUMANIKD_VERSION`, so it
installs the version you asked for and not the latest release.

## What's new in v0.1.34

**Installs on a new Mac.** A new Mac has no `/usr/local/bin` folder, and the installer
stopped with `mv: rename ... No such file or directory` after you typed your password.
The installer, and the app's **Update humanikd** button, now create the folder first.

**A clear message when there is no terminal.** When the install folder needs your
password and there is nowhere to type it (an agent's shell, CI), the installer now stops
before downloading anything and tells you to run it in Terminal. It also removes its
temporary files however it ends.

**A shorter install command.** `curl -fsSL https://app.humanik.io/install.sh | sh` fits
on one line when pasted. `humanikd upgrade` and the update notices print it too.

## What's new in v0.1.33

**A finished answer is no longer thrown away.** When Claude Code had answered a job and
then failed while closing, humanikd reported the whole job as failed. One example: a
plugin's end-of-session hook could not find `node`. An office then answered with its
backup model instead, and that answer was charged to your credits. humanikd now keeps
the answer and writes the error to its log. A job you or Humanik stopped is still
reported as stopped.

**Claude Code hooks can find your programs.** humanikd runs as a background service, and
a service gets a short PATH (`/usr/bin:/bin:/usr/sbin:/sbin` on a Mac). Plugin hooks that
run `node` or another program installed with Homebrew failed with "command not found".
Jobs now get the same extra folders humanikd already searches: Homebrew,
`/usr/local/bin`, `~/.local/bin` and npm's global folder.

**Everything means every tool.** With `allowed_tools: ["*"]`, a job that did not list its
tools was refused. It now gets every built-in tool plus every MCP server and connector
your Claude Code setup has.

**Files between this computer and Humanik.** An office tool can upload a file from this
computer straight to storage, or save a file here, but only in the folders you allow
(`local_files` in the config; **Folders jobs may use** in the app). humanikd's and
Claude Code's own files are always refused.

**Optional file scope.** You can limit file tools and commands to set folders. Both are
off by default. See CONFIG.md.

**Large output no longer ends a job.** One output event can be up to 64 MB. A larger one
is skipped and the job continues.

## What's new in v0.1.32

**Chat notifications use one request for every workspace.** Before, the app asked Humanik
for your chats once per workspace, every few minutes and each time you switched back to it,
which slowed chat lists for everyone. It now asks once. Switching back to the app refreshes
your chats and notifications at most once a minute. A failed refresh keeps what you already
have.

Notifications cover your chats with AI employees. Chats your Nova has with them are no longer
included, because you are not a member of those chats.

## What's new in v0.1.31

**No visible changes.** The app no longer carries code for a HumaChat request that
Humanik has retired. Nothing in the app used it.

## What's new in v0.1.30

**The app updates itself.** Before, **Update now** replaced humanikd only, and
nothing said the app was out of date, so a Mac could run the newest humanikd with
an app several versions old (missing the Frameworks and Models pages). Now the
app checks its own version too. When it is older than the newest release,
**Update now** replaces it after humanikd: it downloads the app, checks it against
its published checksum, then the app closes and opens again on the new version.
The tray, the update button at the top of the window, Overview and the Updates tab
all count an out-of-date app.

An app older than v0.1.30 cannot update itself. Run the install command once:

```bash
curl -fsSL https://github.com/humanikio/humanikd-dist/releases/latest/download/install.sh | sh
```

```powershell
irm https://github.com/humanikio/humanikd-dist/releases/latest/download/install.ps1 | iex
```

## What's new in v0.1.29

**Every screen says why Claude Code was not found, and how to fix it.** Before, a
`binary:` line in `config.yaml` naming a Claude Code that had been moved showed as
"Claude Code is not installed", with the install command. Installing again could not
fix that. Now the message names the line and where Claude Code actually is. The
Claude Code page has **Remove the line**, which shows the change to `config.yaml`
before saving it, and `humanikd fix claude` does the same in a terminal. The Chrome
checklist starts with "Claude Code is installed", and Overview lists the problem under
**Needs you**.

## What's new in v0.1.28

**Windows: the log no longer grows without limit.** humanikd starts a new log file
once `serve.log` passes 8 MiB. On Windows the app kept `serve.log` open in a way that
blocked this, so while the app was open the log kept growing. macOS and Linux were
not affected.

**Windows: Docker is found in more places.** humanikd now also looks for `docker.exe`
in Docker Desktop's folder and in `System32`.

**Tested on Windows before every release.** Each release now runs the tests on
Windows, macOS and Linux first. On Windows this includes the Chrome checks from
v0.1.26: finding the Claude extension's registry entry and seeing that Chrome is open.

## What's new in v0.1.27

**Windows: the app no longer crashes while a command runs.** Pressing **Update
Claude Code** crashed the page with "u is not a function" once the command printed
its second line. **Update now**, the service buttons and linking use the same output
panel, so they could crash the same way. The command itself kept running. macOS was
not affected.

## What's new in v0.1.26

**Claude Code 2.1.300 or newer is needed for the browser.** Each release now names
the oldest version of each framework it works with. When this computer uses Claude
Code, OpenClaw or Ollama and its version is too old, the app says so on the
framework's page, on **This machine › Overview**, **Agent** and **Updates**.
**Update Claude Code** runs Claude Code's own `claude update`. Until Claude Code is
updated, browser jobs are refused with the reason and linking Chrome does not
start; other jobs still run. See [Claude Code](docs/claude-code.md#claude-code-version).

**Windows: the Chrome checklist.** "Chrome is open" is now checked on Windows.
"Chrome can reach Claude Code" is read from the registry; when it cannot be
confirmed, the page says it could not check, instead of "not yet". In v0.1.25 both
lines always showed "not yet" on Windows, even when jobs could use Chrome.

**Linking Chrome says what went wrong.** When Claude Code does not reach Chrome,
the message now includes the Claude Code version and what it answered.

## What's new in v0.1.25

**Check this if jobs on your computer use Gmail, Drive or other connectors.** With
**My Claude Code** (the default), which connectors and MCP servers jobs may use is
now decided by Claude Code's own settings: the `permissions.allow` list in
`~/.claude/settings.json`. Claude Code already added that list to every job, so a
setting in humanikd could only ever add to it. Connector rules you had in
`allowed_tools` are kept for the separate setup and no longer used with My Claude
Code. The app shows a warning for each one and a **Turn on here** button. See
[Claude Code](docs/claude-code.md#which-claude-code-setup-jobs-use).

**Browser jobs use only this computer's Chrome.** Claude in Chrome belongs to your
Claude account, so a job could see Chrome on your other computers, and asking to
switch browsers showed a "Connect?" prompt on all of them. Now humanikd links jobs
to the Chrome on this computer (**Link this computer's Chrome** in the app, or
`humanikd chrome link`), never lets a job switch browsers, and stops a job that
picks another one.

**New pages in the app: Frameworks and Models.** **Frameworks > Claude Code** shows
the account jobs run as, your connectors and MCP servers in three groups (from
your Claude account, added on this computer, from plugins), the browser, and the
exact command humanikd starts for each job, with a button to copy it.
**Frameworks > OpenClaw** and **Models > Ollama** show those programs. Each section
says whether humanikd sets it or the program itself does.

**Choose which Claude Code setup jobs use.** **My Claude Code** uses the Claude Code
you use in Terminal. **Separate setup for jobs** uses its own folder
(`~/.humanikd/claude`) with its own sign-in, so your hooks and `CLAUDE.md` stay out
of jobs. Each setup keeps its own browser switch, and the separate setup its own
MCP servers, so switching back and forth loses nothing.

**Sign in to Claude Code from the app**, with a **Cancel** button if you close the
browser tab. Links that open your browser now show an arrow.

**For `config.yaml`:** two new keys, `backend.claude_agent.claude_dir` and
`backend.claude_agent.setups`. Older humanikd refuses a file that has them, so the
app writes them only when your settings need them. See
[Claude Code](docs/claude-code.md#in-configyaml).

## What's new in v0.1.24

**Updates can no longer break a machine by installing an older version.** A test
build was offered the previous release as an "update", and that older version could
not read the newer settings, so it started with the wrong settings and did not come
back. Now:

- a test build is never offered an older release;
- the app never installs a humanikd older than itself;
- the app and the install command first check that the new version can read your
  settings, and stop without changing anything if it cannot.

**Running the install command again restarts humanikd.** If humanikd is running, the
installer restarts it on the new version (on Windows it stops it, replaces it and
starts it again), and says "Updated X -> Y". A stopped service stays stopped.

**`humanikd service start` works after a crash loop on macOS.** It used to fail with
`Load failed: 5: Input/output error` when humanikd had been failing to start.

## What's new in v0.1.23

**This computer stays awake while it works.** Before, a laptop left alone could
fall asleep in the middle of a job and freeze it. humanikd now keeps the computer
awake while a job runs, and lets it sleep as usual between jobs.

**A Sleep tab in the Humanik OS app.** Under **This machine > Sleep** you choose:
let it sleep, stay awake while working, or always ready for jobs (optionally only
while plugged in). You can also keep the screen on for browser jobs. The tab shows
what your computer reports right now. It needs no permission and changes none of
your system settings. The same setting is `power:` in `config.yaml`.

**Save is always in reach.** On the Agent, Access, Sleep and Settings file tabs,
the save buttons stay at the bottom of the window while you scroll, and say
whether you have unsaved changes.

## What's new in v0.1.22

**Windows: no more terminal windows opening on their own.** The Humanik OS app
checks humanikd's status every 10 seconds, and on Windows each check opened a
terminal window for a moment. Those checks, and the ones on the Agent tab, now
run hidden.

**A crash now shows the error.** If a screen in the app fails, it shows what
went wrong, with **Copy details**, **Try again** and **Reload the app**, instead
of "Application error: a client-side exception has occurred". If you see it,
copy the details and send them to us.

## What's new in v0.1.21

**The Humanik OS desktop app.** The install command now also installs the app on
macOS and Windows: chats with your AI employees (on this machine and in the
cloud), this machine's status, settings, log and updates, and system
notifications. It opens at login, hidden in the menu bar or tray, so
notifications keep coming after a restart. Skip it with `HUMANIKD_NO_APP=1`. See
[The Humanik OS app](docs/desktop-app.md) and [Notifications](docs/notifications.md).

**Sign-in and update warnings come through the app.** While the app is running and
allowed to notify, humanikd hands its warnings to it, so they show as Humanik OS
and a click opens the right page. Without the app, humanikd shows them itself as
before.

**Every download is checked.** The macOS and Linux installer now checks each file
against its published checksum and refuses one that does not match, as the
Windows installer already did. A missing checksum on the latest release also
stops the install.

**Signatures you can verify.** Each file now has a cosign bundle
(`.sigstore.json`) instead of a bare `.sig`. The old `.sig` files had no
certificate, so they could not be checked. See
[Verify a download](#verify-a-download-recommended).

## What's new in v0.1.20

**The daemon warns you when a newer release is available.** Each time it starts it
checks the public release in the background, retrying for about 13 minutes because
boot-time Wi-Fi is often not up yet. If a newer release exists it logs the install
command, and when running as the logged-in user it also raises a desktop
notification — at once for a release it has not warned about, then at most once
every 12 hours for the same release. Builds made from source log it only; nothing
is installed automatically.

**Re-auth prompts now survive a daemon restart.** The "sign in required"
notification was rate-limited in memory, so a crash-and-restart loop could notify
on every restart. Both update and re-auth limits now live in
`~/.humanikd/notify-state.json`, so a restart does not reset them. A failed
notification also does not use up the window; the next start tries again.

**Windows gets real desktop notifications.** The re-auth and update warnings now
show a Windows toast instead of doing nothing. macOS and Linux continue to use
their native notifiers.

## What's new in v0.1.19

**The daemon itself is unchanged. This release marks changes on the HumanikOS side that an
agent on your machine will notice, and adds documentation.** Upgrading is optional.

**Office tools come from the office's own tool list.** An agent running here is offered
exactly the tools the office can run: the tools HumanikOS ships with every office, plus each
endpoint your integrations declare, as its own named tool. Tools that belong to the office's
own agent framework, such as its shell, are no longer offered, so they no longer fail with
`unknown tool`.

**Pictures from office tools now reach the agent.** A picture attached to a chat message, for
example, arrives as an image the agent can see, alongside the tool's text. This needs
v0.1.12 or later, which already knew how to show them; the pictures were being lost before
they reached this machine.

**New documentation** in the [docs](docs/) folder: how humanikd works, how office tools reach
your machine, security, files and logs, and troubleshooting.

## What's new in v0.1.18

**`humanikd version` now tells you whether you are current.**

```
$ humanikd version
humanikd 0.1.17
update available: 0.1.17 → 0.1.18
upgrade in place with:
  curl -fsSL https://github.com/humanikio/humanikd-dist/releases/latest/download/install.sh | sh
```

Before, it printed the number and nothing else, so the question people actually
have needed a second command they had no reason to know about. A machine showing
an old version next to a console showing a new one looks correct, and an install
that quietly did not replace the binary was invisible.

The check is quick and optional. If this machine is offline or the check is slow,
the version still prints at once and nothing else is shown. `humanikd upgrade` is
still the command that reports a failed check, because there the check is the
whole job.

## What's new in v0.1.17

**An agent turn now gets two hours, not thirty minutes.** The default
`request_timeout` for both agent backends is now `2h`.

This machine is the outer bound for any job it runs: whatever HumanikOS allows, a
lower ceiling here is the one that ends the turn. At thirty minutes, long jobs
were being cut while they were still working. A measured browser run, sending
intros and writing 70 rows to a table, was stopped at exactly thirty minutes with
a third of its work unwritten.

Nothing else changes. A turn that is genuinely stuck is still caught much earlier,
because HumanikOS stops a job that goes quiet.

**If your `config.yaml` sets `request_timeout` yourself, it is unchanged.** Edit it
to `2h` and restart the daemon if you want the new ceiling:

```
humanikd service restart
```

## What's new in v0.1.16

**Cancelled jobs now stop.** When HumanikOS cancels a job, for example because the
office that asked for it gave up, the daemon now stops the work. Before, the cancel
was ignored and an agent turn kept running, editing files and calling tools, until
its own deadline of up to 30 minutes.

- A Claude Code run is stopped with SIGTERM, so it can end its shell commands
  cleanly. If it is still running 10 seconds later, it is killed. On Windows it is
  killed straight away, because Windows has no SIGTERM.
- An OpenClaw turn is stopped with `chat.abort`. Before, a turn the daemon stopped
  waiting for kept its place in the harness's queue, and later prompts on that
  conversation waited behind it until the harness restarted.
- A stopped job reports `cancelled`, and a job that ran out of time reports
  `timeout`. The two used to be reported the same way.

**Settings files in the agent's workspace are no longer loaded.** Claude Code now
runs with `--setting-sources user`. It reads your own settings in `~/.claude`, but
not `.claude/settings.json` or `.claude/settings.local.json` inside the workspace
directory. That directory belongs to the agent. On a device whose tool ceiling
allows `Write`, an agent could otherwise add a hook there, and the hook would run
shell commands on a later turn, outside the ceiling.

If you relied on project settings inside `~/.humanikd/ws`, move them into your user
settings.

## What's new in v0.1.15

Corrections to what v0.1.14 said about the browser, from running it. No behaviour
changed; what the daemon tells you did.

**The browser surface reaches past this machine.** v0.1.14's notes described "your
real browser" as though it meant the one on the device. Pairing is per Claude Code
account, so a browser on another computer is reachable from a job here. Measured on
a macOS device that listed a connected Windows browser.

`humanikd verify` now says **"on this machine"** where it means it. A missing local
browser reads as *not observed here* rather than *nothing is reachable*, because
`pgrep` cannot see another host and nothing outside the agent's own session can
enumerate paired browsers.

**More than one paired browser needs a human.** When two or more are paired, Claude
Code asks which to use before acting. A headless device has nobody to answer, which
makes this a second step that cannot be automated, alongside per-site permissions.
Pair one browser per account on any device meant to run unattended. What a headless
job does on hitting this is not yet measured, so `verify` states it as a caution
rather than a documented failure.

## What's new in v0.1.14

### A device can now drive your browser — if you turn it on

A Claude Code device can open pages, click, type, read the console and fill forms
in **your** real browser, using the sessions you are already signed into. No OAuth
to set up, no connector to configure.

**It is off by default and stays off until you say otherwise.** `humanikd setup`
asks once, defaults to no, and writes the config for you if you say yes.

This is a different kind of permission from everything else on a device, and worth
one paragraph before you enable it. Every other tool acts on the machine, inside a
working directory the daemon derives — that directory is the blast radius, which is
why a read-only tool ceiling is a real protection. The browser is not bounded by
it. It acts as you, everywhere you happen to be logged in: mail, banking, cloud
consoles, your own admin panels. Nothing in `config.yaml` makes that smaller.

**It is not bounded by the machine either.** Browsers pair to your Claude Code
**account**, not to a host, so a browser signed in on a different computer — a
different operating system, even — is reachable from a job running on this device.
Enabling this scopes the capability to every browser paired to that account, not to
the box humanikd is installed on.

Turning it on takes **two** lines, and both are required:

```yaml
backend:
  claude_agent:
    allowed_tools: [Read, Grep, Glob, mcp__claude-in-chrome]
    chrome:
      enabled: true
```

`chrome.enabled` loads the browser tools; `allowed_tools` permits them. One
without the other is the quiet failure — the tools appear and every call is
refused. `humanikd verify` says which half is missing. Note the **hyphens**: unlike
connector names, this one is not normalised, and the underscore spelling matches
nothing while reading as configured.

**Four things you have to do by hand**, in this order: install the Claude
extension and sign in, run `claude --chrome` once, **quit and reopen your browser**
(it reads the handshake only at startup, and skipping this is the most common
failure by a wide margin), then grant the sites you want reachable in the
extension's own settings. `humanikd verify` re-checks the first three and lists
whatever is outstanding. It cannot see the fourth.

**If `ANTHROPIC_API_KEY` is set where the daemon can see it, the browser silently
does nothing.** Claude Code disables the integration for API-key credentials, with
no error. `verify` now looks in three places — the service definition, the launchd
session, and your shell — and names the one it found, because the remedy differs
and "the daemon's environment" is usually not the terminal you are standing in.

Concurrent jobs on one device **share one browser and are not isolated from each
other**: listing tabs returns every tab. There is no per-job profile. If jobs must
not see each other's browsing, dedicate a machine.

Devices set to `mcp.scope: isolated` refuse to enable the browser at all. Isolated
hides the connectors you configured, but it cannot hide the browser — that server
is built into Claude Code rather than configured in a file — so allowing both would
hide your Gmail while handing over your live session.

Full details: [Claude in Chrome](https://code.claude.com/docs/en/chrome) for the
extension itself, and CONFIG.md for the device side.

## What's new in v0.1.13

### ⚠️ Windows laptops — one command needed after upgrading

If you installed auto-start on **v0.1.10, v0.1.11 or v0.1.12**, run this once
after upgrading:

```powershell
humanikd service install
```

Those builds registered the logon task with Windows' own default settings, which
are written for an app you launch occasionally rather than a daemon. On a laptop
that meant it **would not start if you logged in on battery, was killed the moment
you unplugged the charger, and was killed again after 72 hours** — with nothing to
restart it. It reported healthy the whole time.

v0.1.13 turns all of that off explicitly. But **upgrading alone does not fix an
already-registered task** — the settings live in the task, not the binary. The
command above replaces it in place. Desktops on mains power were mostly unaffected.

### Everything else

**The agent can open the files it is given.** Turns that carry a screenshot or a
document now work end to end. The files were being written correctly all along;
the agent was handed a path it could not open and reported that nothing had
arrived. See [What this writes to your disk](#what-this-writes-to-your-disk).

**There is a log now.** `~/.humanikd/serve.log`, written however the daemon was
started. A background daemon on Windows previously wrote nowhere at all.

**A typo in `config.yaml` fails loudly.** Unknown or misplaced keys used to be
discarded in silence, so the machine ran on defaults while the file on disk said
otherwise. The reported case was `allowed_tools` written at the top level instead
of under `backend.claude_agent`: it parsed, nothing complained, and every tool
call was refused — indistinguishable from "MCP is broken". The daemon now names
the offending key and line at startup, and `humanikd verify` fails rather than
reporting on a config that is not in effect.

**`humanikd upgrade` no longer tells a local build it is current.** If you built
from source, its version number outranked every release, so `upgrade` reported
nothing to do while the machine sat several releases behind.

> **`service install` says `Access is denied`?** That is a Task Scheduler policy
> on the folder, not something humanikd needs. v0.1.13 tries a subfolder first,
> which avoids it on most machines; if it still appears, run the command **once**
> from an Administrator PowerShell. The task it creates is still unprivileged.

> **Upgrading from v0.1.9 or earlier on Windows?** `humanikd service install` also
> removes the old system service those builds registered — the one that could never
> start. If it says it needs elevation, run `sc.exe delete humanikd` once as
> administrator.

## If something is wrong

Start with `~/.humanikd/serve.log` and `humanikd verify`, then see
[Troubleshooting](docs/troubleshooting.md).

## Staying up to date

The installer always fetches the **latest** release, so re-running it upgrades in
place:

```bash
curl -fsSL https://app.humanik.io/install.sh | sh
```

`humanikd upgrade` tells you whether a newer version exists (it doesn't modify
anything — it just checks and prints the command above). To pin a specific version
instead of latest:

```bash
curl -fsSL https://app.humanik.io/install.sh | HUMANIKD_VERSION=v0.1.0 sh
```
