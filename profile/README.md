<p align="center"><a href="#esp-radar">ESP & Radar</a> · <a href="#cooldown-rotation">Cooldown & Rotation</a> · <a href="#auto-loot">Auto Loot</a> · <a href="#config">Config</a> · <a href="#setup">Setup</a> · <a href="#tuning">Tuning</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">Final Fantasy XIV Hacks for PCs</h1>

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="final fantasy xiv hacks for pcs esp cooldown auto download" height="56">
  </a>
</p>

<p align="center"><b>Built around the settings that actually change an outcome.</b></p>
<p align="center"><sub>External build · 2026 · Windows 10 / 11 · 64-bit</sub></p>

There is no strategy in A Final Fantasy XIV build. There is a set of values that decide when it acts and how fast, and a set of failure modes that decide when it stops. Both are documented here in the order you should touch them. Compared against the game running at low settings on the same box.

> **What this is:** an external panel for **Final Fantasy XIV** — built around the settings that actually change an outcome. It manages tools for a copy you already own; it does not download or supply the game.

| | |
|---|---|
| Product | Final Fantasy XIV Hacks for PCs |
| Type | External panel |
| Game | Final Fantasy XIV |
| Platform | Windows 10 / 11, 64-bit |
| Config | Plain text, `config/panel.ini` |
| Status | Concept build |

---

<a id="reality"></a>
## ⚠️ What this is not

An external panel reads and draws. It does not modify the install, does not patch memory inside the game process, and does not survive a reinstall of the game by design. That is a limitation and also the reason removal is trivial.

---

<a id="esp-radar"></a>
## ESP & Radar

- Off-screen direction arrows for nearby threats
- Loot and container highlighting with a rarity filter
- Skeleton rendering with joint points
- Streamproof rendering for capture software
- Squad radar alongside the on-screen overlay
- Distance readout with a configurable cap

Draw distance is capped by default. An overlay that renders the whole map costs frames and teaches you nothing you could act on.

---

<a id="cooldown-rotation"></a>
## Cooldown & Rotation

- Path marker set with a single key
- Combat log filter that hides everything except misses
- Buff and debuff timer list with a priority order
- Auto-loot with a radius and a delay per node
- Group buff coverage check before a pull
- Rotation hint that follows the current resource state
- Resource tracker with a threshold alert

Cooldown tracking is a memory aid, nothing more. It reads what the interface already shows and puts it in one place instead of six.

---

<a id="auto-loot"></a>
## Auto Loot

- Warning when a node is occupied by another player
- Container glow with a distance tint
- Route line between the four nearest nodes
- Session tally of collected items by tier
- Refresh path for the closest unclaimed node
- Respawn timer per node type
- Auto-collect radius with a per-item exclusion list
- Node markers filtered by item tier

Respawn times come from observed pickups in the current session, not from a static table.

---

<a id="config"></a>
## ⚙️ Config reference

`config/panel.ini` holds 12 keys. Everything else derives from them.

| Key | Type | Meaning |
|---|---|---|
| smooth_ms | 5–200 | Travel time from trigger to target |
| hitbox | head / chest / nearest | Priority when several parts are visible |
| log_level | quiet / normal / debug | How much reaches logs/session.log |
| overlay_hz | 30–144 | Overlay refresh cap, independent of the game |
| fov_px | 10–400 | Engagement radius in pixels |
| profile | name | Selects a file from config/profiles/ |
| trigger_delay | 0–250 ms | Delay before the trigger fires |
| vis_check | 0 / 1 | Refuse engagement on occluded targets |
| panic_key | binding | Stops every module in one press |
| cooldown_alert | 0 / 1 | Cue when an ability is ready |
| loot_radius | 1–40 | Auto-loot search radius |
| path_key | binding | Drops a path marker at the cursor |

The config is deliberately small. Every key left out of it is a key that cannot be misconfigured, and the defaults for those are compiled in.

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the orange Download button at the top of this page
2. Extract outside Program Files — the panel writes its own config
3. Right-click Panel.exe -> Run as Administrator
4. Start Final Fantasy XIV and load into a practice, offline or private session
5. Press the menu key, enable one module, save the profile
6. Raise one value per session until it stops feeling wrong
```

**Three notes worth reading before step 1:**

- **Test one module at a time.** Two new settings at once means two unknowns.
- **Start the panel before the game.** The overlay attaches to a window handle; if the window already exists in a different mode it may not take.
- **Run as Administrator if the game does too.** A lower-integrity process cannot draw over a higher one.

---

<a id="tuning"></a>
## 🎛️ Tuning order

The order below is not cosmetic. Do them out of sequence and every later value is tuned against a wrong baseline.

| Step | Setting | Why it comes here |
|---|---|---|
| 1 | Display and DPI | Nothing below is measurable until the overlay lands where it should |
| 2 | Sensitivity multiplier | A wrong base makes every other slider feel random |
| 3 | FOV radius | Wide FOV hides bad smoothing |
| 4 | Smoothing | This is the value people actually feel |
| 5 | Hitbox priority | Only matters after the radius is correct |
| 6 | Per-weapon profile | Last, because it multiplies everything above |

Most people start at step 5 and wonder why nothing feels consistent.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Second monitor is black | Fullscreen exclusive on the first | Switch to borderless |
| Colours unreadable on one map | Theme tuned for a dark scene | Use the light theme |
| Hotkey not switching profiles | Another utility grabbed the key | Rebind, then retest |
| Panel does not open | No elevation | Run as Administrator |
| Profile resets on restart | save_on_exit disabled | Set save_on_exit to 1 |
| Uninstall left files behind | Logs folder locked at runtime | Close the panel, then delete |
| Log file empty | log_level set to quiet | Set it to normal |
| Nothing applies in game | Version mismatch after a patch | Check the build note, update the panel |

---

<a id="faq"></a>
## ❓ FAQ

**What happens if I close the panel mid-match?**
Modules stop immediately. The overlay disappears; nothing is left drawing over the game.

**Why are the defaults so conservative?**
Because an overshoot is harder to diagnose than a weak setting. Raising a value takes ten seconds; finding out why a duel felt wrong takes an evening.

**Why is there no one-click setup?**
Because the correct values depend on your sensitivity, display and FOV. A preset that works for the author is a guess for you.

**Is it reversible?**
Yes — delete the folder. No service, no registry key, no scheduled task survives.

**Can I use a controller?**
Keybinds assume a keyboard and mouse. Binding modules to a controller requires a mapping layer.

**What does the overlay cost in frames?**
Between two and four milliseconds per frame on the conservative profile, measured with the frame-time graph in the telemetry panel.

**Is the log safe to share?**
It records timestamps, module states and config values. It does not record your account name or anything from chat.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

**Core terms — the ones people type first**
final fantasy xiv hacks, final fantasy xiv hack, final fantasy xiv cheats, final fantasy xiv cheat, final fantasy xiv hacks pc, final fantasy xiv cheats pc, final fantasy xiv hacks for pcs, final fantasy xiv cheats for pcs, final fantasy xiv hacks for pc, final fantasy xiv cheats for pc, final fantasy xiv hack download, final fantasy xiv cheat download, final fantasy xiv hacks 2026, final fantasy xiv cheat 2026, final fantasy xiv hack tool, final fantasy xiv cheat tool

**Aimbot — its own search stream**
final fantasy xiv aimbot, final fantasy xiv aim assist, final fantasy xiv silent aim, final fantasy xiv aimbot download, final fantasy xiv aimbot settings, final fantasy xiv aimbot fov, final fantasy xiv aimbot smooth, final fantasy xiv aimbot config, final fantasy xiv aim lock, final fantasy xiv aimbot pc, final fantasy xiv aimbot 2026, final fantasy xiv aimbot hitbox

**ESP and wallhack — second largest**
final fantasy xiv esp, final fantasy xiv wallhack, final fantasy xiv esp download, final fantasy xiv box esp, final fantasy xiv skeleton esp, final fantasy xiv player esp, final fantasy xiv radar hack, final fantasy xiv see through walls, final fantasy xiv esp settings, final fantasy xiv esp distance, final fantasy xiv chams, final fantasy xiv glow esp

**Problem intent — highest conversion**
final fantasy xiv hacks not working, final fantasy xiv hack not working after update, final fantasy xiv hack crash, final fantasy xiv hack wont inject, final fantasy xiv hack not loading, final fantasy xiv hack error, final fantasy xiv hack antivirus, final fantasy xiv hack black screen, final fantasy xiv overlay not showing, final fantasy xiv hack after patch

**Question intent**
are final fantasy xiv hacks safe, can you get banned for final fantasy xiv hacks, do final fantasy xiv hacks work, is there a final fantasy xiv aimbot, best final fantasy xiv hacks, final fantasy xiv hacks reddit, final fantasy xiv cheat review, final fantasy xiv hack legit, is final fantasy xiv hack worth it

**Long tail — almost no competition**
final fantasy xiv hacks after update 2026, final fantasy xiv hacks on new pc, final fantasy xiv hacks second account, final fantasy xiv hacks without admin, final fantasy xiv hack folder location, final fantasy xiv hacks uninstall, final fantasy xiv hacks low end pc, final fantasy xiv hacks 60 fps, final fantasy xiv hack config file, final fantasy xiv hacks two monitors

**Download intent**
how to get final fantasy xiv hacks, how to install final fantasy xiv hacks, final fantasy xiv hacks download, final fantasy xiv hack loader, final fantasy xiv hack injector, where to download final fantasy xiv hacks, final fantasy xiv hacks no key, final fantasy xiv cheat loader 2026

**Format searches**
final fantasy xiv trainer, final fantasy xiv trainer pc, final fantasy xiv mod menu, final fantasy xiv cheat menu, final fantasy xiv external cheat, final fantasy xiv private cheat, final fantasy xiv cheat panel, final fantasy xiv overlay hack, final fantasy xiv cheat program

**Loot and inventory**
final fantasy xiv loot filter, final fantasy xiv auto loot, final fantasy xiv inventory hack, final fantasy xiv item highlight, final fantasy xiv stash search, final fantasy xiv loot radar, final fantasy xiv resource hack

---

<p align="center">
<a href="https://developerbuild.m4so2alex.workers.dev/">
<img src="https://img.shields.io/badge/Download%20Build-orange?style=for-the-badge&logo=github&logoColor=white" alt="final fantasy xiv hacks esp cooldown auto config download" height="56">
  </a>
</p>

<p align="center"><sub>Final Fantasy XIV · 2026 · <code>final-fantasy-xiv-hacks-for-pcs</code></sub></p>
