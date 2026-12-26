# hypr-spotlight-harness (hypr-harness)

a lightweight system-operator command bar, push-to-talk voice agent,
and slide-in continuous Quake console for Arch Linux and Hyprland
(a Wayland tiling window manager), driven by Google Gemini, with the
model negotiated at runtime from Gemini's advertised model list — no
model name is hardcoded anywhere. three doors into the same operator:
a pill, a microphone, and a console that drops out of the ceiling
like it pays rent there.

## the three modes

- **spotlight (`SUPER + SPACE`)** — an ephemeral floating pill search
  bar styled with `wofi`, for fast one-off system operations,
  queries, and widget triggers. auto-dismisses on focus loss or ESC
  (`close_on_focus_loss=true`). try `check disk space`, `model`
  (opens the model picker), or `history pacman`.
- **voice (`SUPER + SHIFT + SPACE`)** — push-to-talk. tap once and
  speak naturally; it streams audio at 16kHz mono, calibrates the
  ambient noise floor, auto-stops after 1.2s of silence (streaming
  voice activity detection, VAD), and executes via Gemini multimodal
  transcription. tap again to submit manually instead.
- **quake (`SUPER + \``)** — a slide-in dropdown console on a special
  workspace (`special:quake_operator`) for multi-turn conversations.
  type `/` for a live command dropdown (`/history`, `/model`,
  `/clear`, `/status`, `/help`, `/reset`, `/exit`) and `@` to
  autocomplete a file reference; on submit, the referenced file's
  contents are injected into Gemini's context. pressing the keybind
  again slides it away.

all three share one memory: a rolling context buffer
(`/tmp/hypr-spotlight.buffer.json`, auto-expires after 15 minutes of
inactivity) syncs spotlight and voice actions into the quake session,
and every prompt and outcome is appended as JSON Lines to
`~/.local/share/hypr-spotlight/history.jsonl`.

## how it behaves

- **runtime model negotiation.** on use, the harness asks Gemini's
  models-list endpoint what currently exists, filters to
  general-purpose chat models that clear its capability floor
  (`generateContent`, input ≥ 65,536 tokens, output ≥ 2,048 tokens,
  specialist embedding/image/audio/live families excluded — the same
  model also transcribes voice audio), and picks the cheapest
  sufficient one deterministically. Gemini's list advertises neither
  pricing nor input modalities, so "cheapest" is approximated by the
  provider's tier vocabulary (lite-ish < flash < unmarked < pro-ish,
  stable before preview, newer version first within a tier) and
  modality is handled by exclusion plus description hints; the full
  policy and its limits are documented in `model_negotiation.ts`.
  the advertised list is cached for 24h
  (`~/.config/hypr/harness/models-cache.json`); a stale cache is used
  with a warning if the network is down, and with no cache
  negotiation fails loudly instead of falling back to an invented
  name. switch models with `/model` in quake or `model` in spotlight
  — the picker shows what Gemini advertises today, cheapest
  sufficient first, and a saved choice is honored while Gemini still
  advertises it. to pin one explicitly, set
  `HYPR_HARNESS_MODEL=<model-id>` (used verbatim, skips negotiation)
  or type `/model <model-id>`.
- **autonomous tool loop.** safe read-only inspection commands
  (`grep`, `cat`, `hyprctl`, `pacman -Q`, `systemctl status`) run
  across up to 8 reasoning iterations. if a command fails in quake,
  its exit code and stderr go back into Gemini for diagnosis and a
  corrected retry.
- **output routing.** plain shell output (`df`, `free`, `uptime`,
  `ip a`) renders inline; tabular data, long output (> 25 lines), or
  explicit visual guides open in a centered floating kitty window
  (`hypr-harness-floating`); forms and graphs spawn Wayland-native
  GTK dialogs via `yad`. safety intercepts put interactive
  confirmation barriers in front of process flooding, fork bombs,
  and destructive deletions.

## prerequisites

- Arch Linux (or any Linux distribution running Hyprland under
  Wayland), Hyprland 0.57+ (`hyprland.lua` or legacy
  `hyprland.conf`)
- [Bun](https://bun.sh/) v1.2+, and `kitty`
- recommended utilities: `ffmpeg` (voice capture and silence
  detection), `wofi` (the spotlight bar), `yad` (GTK dialogs),
  `fzf` (terminal wizard fallbacks), `libnotify` (`notify-send`
  desktop alerts)

## install

clone the repository anywhere and run the installer — it does the
linking, you do the watching:

```bash
git clone https://github.com/casuconsulto/hypr-spotlight-harness.git
cd hypr-spotlight-harness
./install.sh
```

the installer checks system dependencies (`bun`, `kitty`, `wofi`,
`ffmpeg`), links the repository into `~/.config/hypr/harness`,
generates a `~/.config/hypr/harness/.env` (mode `600`) if one is not
already present, and links `hypr-spotlight`, `hypr-quake-toggle`,
and `hypr-voice` into `~/.local/bin/`.

then put your Gemini api key in `~/.config/hypr/harness/.env`:

```ini
GEMINI_API_KEY=<your key>
```

## configure Hyprland

lua (`~/.config/hypr/hyprland.lua`):

```lua
local mainMod = "SUPER"

-- Rules for floating cards and quake dropdown
hl.window_rule({
    name = "hypr-spotlight-floating",
    match = { class = "hypr-harness-floating" },
    float = true,
    center = true,
    size = "700 450",
    focus_on_activate = true,
})

hl.window_rule({
    name = "hypr-quake-operator-rule",
    match = { class = "hypr-quake-operator" },
    float = true,
    size = "1280 400",
    move = "0 30",
    focus_on_activate = true,
})

-- Animation curve for smooth slide-in
hl.animation({ leaf = "specialWorkspace", enabled = true, speed = 5, bezier = "overshot", style = "slidevert" })

-- Keybindings
hl.bind(mainMod .. " + SPACE", hl.dsp.exec_cmd("~/.local/bin/hypr-spotlight"))
hl.bind(mainMod .. " + SHIFT + SPACE", hl.dsp.exec_cmd("~/.local/bin/hypr-voice"))
hl.bind(mainMod .. " + grave", hl.dsp.exec_cmd("~/.local/bin/hypr-quake-toggle"))
```

legacy config (`~/.config/hypr/hyprland.conf`):

```ini
windowrule {
    name = hypr-spotlight-floating
    match:class = hypr-harness-floating
    float = yes
    center = yes
    size = 700 450
    focus_on_activate = true
}

windowrule {
    name = hypr-quake-operator-rule
    match:class = hypr-quake-operator
    float = yes
    size = 1280 400
    move = 0 30
    focus_on_activate = true
}

animation = specialWorkspace, 1, 5, overshot, slidevert

bind = SUPER, SPACE, exec, ~/.local/bin/hypr-spotlight
bind = SUPER SHIFT, SPACE, exec, ~/.local/bin/hypr-voice
bind = SUPER, grave, exec, ~/.local/bin/hypr-quake-toggle
```

reload Hyprland, so it notices its new toys:

```bash
hyprctl reload
```

## structure

the repository is installed/linked to `~/.config/hypr/harness/`.

- `bin/` — the three launchers: `hypr-spotlight` (wofi bar),
  `hypr-quake-toggle` (dropdown toggle), `hypr-voice` (push-to-talk
  recording and submission)
- `ui/` — `style.css` (dark pill theme for wofi) and `wofi.conf`
  (line configuration and window geometry)
- `agent.ts` — Gemini client, tool definitions, inspection loop
- `cli.ts` — spotlight CLI coordinator, session history, model
  switcher
- `quake_console.ts` — quake TUI console, popup autocomplete,
  self-healing retries
- `vad_record.ts` / `voice.ts` — voice activity detection recorder
  and multimodal transcription client
- `executor.ts` — command runner, notification dispatcher, safety
  intercepts
- `config.ts` / `model_negotiation.ts` — model negotiation wiring,
  pins, api key resolver; runtime model selection against Gemini's
  models list (with `model_negotiation.test.ts`)
- `history.ts` — rolling buffer and persistent JSONL history
- `install.sh`, `package.json`, `tsconfig.json`, `.env.example`

## tests

`bun test` runs the model-negotiation tests
(`model_negotiation.test.ts`).

## license

DO WHAT THE FUCK YOU WANT TO PUBLIC LICENSE (WTFPL). see
[LICENSE](LICENSE) for details.
