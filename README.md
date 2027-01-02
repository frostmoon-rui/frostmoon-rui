<p align="center">
  <img src="./assets/banner.svg" width="900" alt="Hi, I'm frostmoon-rui — Ideas into code, a cat by my side." />
</p>

<p align="center">
  <a href="https://github.com/frostmoon-rui"><img src="./assets/avatar.jpg" width="120" height="120" alt="frostmoon-rui's avatar" /></a>
</p>

<h3 align="center">Hi, I'm frostmoon-rui 🌙</h3>

<p align="center">
  Numerical computing, algorithm implementation, hardware tinkering, and ongoing work on Python bots and Linux homelab tools.<br />
  Exploring how mathematical models and embedded ideas become code that holds up in everyday use.
</p>

<p align="center">
  <a href="https://frostmoonrui.com/">🌐 Website</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/frostmoon-rui/gmn_bot">🐾 Lucky Cat</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/frostmoon-rui?tab=repositories">📦 My repositories</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/frostmoon-rui/gmn_bot/issues">💬 Questions and feedback</a>
</p>

---

### 🐾 Raising a little cat · gmn_bot

[**Lucky Cat · Cat Butler**](https://github.com/frostmoon-rui/gmn_bot) is a QQ bot project under ongoing development, paired with an optional standalone [**autonomy engine**](https://github.com/frostmoon-rui/gmn_bot_autonomy) and a [**Raspberry Pi CM4 Linux deployment hub**](https://github.com/frostmoon-rui/raspberry-pi-linux).

- 🧠 Chat across multiple models, with priorities adjusted to their performance in use, plus bounded offline OCR and systemd-backed nightly reports.
- 🌦️ Weather from multiple sources, maps, and travel information for everyday reminders.
- 🍜 Local food discoveries, connected with [CacheTide](https://github.com/CacheTide)'s public food map.
- 🐱 Stickers, video summaries, and background research. Slow background jobs send one progress notice after 30 seconds.
- 🎵 Official QQ Music links, labeled VIP previews, headless browser capture on Windows and Linux/ARM64, and local vocal/accompaniment separation.

> One small thing done well at a time.

### Public projects and notes

| Project | What is available |
| --- | --- |
| [Lucky Cat](https://github.com/frostmoon-rui/gmn_bot) · [GMN Bot Autonomy](https://github.com/frostmoon-rui/gmn_bot_autonomy) · [GMN Bot Apps](https://github.com/frostmoon-rui/gmn_bot_apps) ([v0.2.0](https://github.com/frostmoon-rui/gmn_bot_apps/releases/tag/v0.2.0)) | QQ weather with passive CMA alerts in cards, on-demand manual earthquake queries, maps, research, authorized local & QQ Music delivery, free-model and transport-disconnect circuit breakers, Beijing-hour paid pacing with one-time reservation settlement and cancellation-drained progress tracking, group repeat deduplication, offline OCR, loopback-only CI, SQLite schema v3 autonomy (grounded multilingual fact supersession, deterministic ranked recall, anonymous filter-reason telemetry, encrypted review handoff, duplicate delivery protection), and 19 verified v0.2.0 clients with Access boundary docs, desktop origin-lock tests, and Android explicit TLS rejection. |
| [Pi GMN Panel](https://github.com/frostmoon-rui/pi-gmn-panel) | Standalone `aiohttp` CM4 operations dashboard on loopback-only Cloudflare Access with optional post-auth SSH navigation (`GMN_PANEL_SSH_URL`), non-blocking JWKS verification, canonical Origin/Referer validation, lockout-preserving bounded login rate limiting, HMAC/CSRF security, authenticated NapCat QQ QR sign-in with unified 1-hour restart cooldown and manual unlock, `/api/model-routes` (`300/600/1000`-line windows + `transport_error`), `/api/voice-bridge` (`200/400/600`-line windows), read-only SQLite WAL snapshots with anonymous autonomy reason breakdown (`detail_counts`), redacted `journalctl` logs, headless QQ Music QR sign-in, and 64 KiB streaming atomic audio uploads for optional Home Assistant and authorized audio controls. Writes require an explicit switch and a verified Access session. |
| [Raspberry Pi Linux](https://github.com/frostmoon-rui/raspberry-pi-linux) | Headless 64-bit Debian 13 CM4 deployment hub pinning GMN Bot and the CM4 home bridge as submodules with systemd guards, standalone `napcat_watchdog.py` and sandboxed `gmn-napcat-watchdog.timer`, Wi-Fi NapCat recovery, and media permission checks. |
| [CM4 Xiaomi Home & Google Home](https://github.com/frostmoon-rui/cm4-mihome-google-home) | Passive 2 GB CM4 running Home Assistant 2026, `ha_xiaomi_home` (CN), and Cloudflare Tunnel to bridge domestic Xiaomi devices to Google Home. |
| [Pi XiaoAi Gemini Bridge](https://github.com/frostmoon-rui/pi-xiaoai-gemini) | Headless Raspberry Pi CM4 bridge connecting XiaoAi Pro (LX06) to the Gemini API via `xiaogpt` with direct pause interruption, filler-TTS skip, bounded voice timeouts (16s model / 30s playback / 12s TTS), 429/timeout backoff, and systemd `Restart=always`. |
| [IP2369 45 W Charger](https://github.com/frostmoon-rui/IP2369-45W) | KiCad 10 Rev 1.4 six-layer, single-side 57-part bidirectional USB-C charger PCB with production files, renders, and offline read-only DRC/ERC/BOM/Gerber/SHA-256 CI. |
| [Xiaomi Pad 6S Pro Triple Boot](https://github.com/frostmoon-rui/sheng-triple-boot) | HyperOS, Windows ARM, and Ubuntu triple-boot display handoff patches, boot menu notes, and checksums. |
| [Frostmoon Website](https://github.com/frostmoon-rui/frostmoonrui_website) | Four-language (`ZH / EN / RU / JA`) static notebook, project portfolio, Observatory playtest, and public food atlas on Cloudflare Workers. |
| [Astrofall Observatory](https://github.com/frostmoon-rui/astrofall-observatory) | A 92-room browser puzzle platformer with two endings, eight deterministic multiplayer modes verified against 15–30% packet-loss and reordering chaos, endless runner, four-edge mobile safe-area touch controls, and four-locale jittered exponential backoff co-op reconnection with foreground recovery. Progression tests check gated paths to all 92 rooms. |
| [Spleeter Local](https://github.com/frostmoon-rui/spleeter-local) · [Magic Eraser](https://github.com/frostmoon-rui/magic-eraser) | Local vocal separation and mask-based Big LaMa image repair. |
| [GPS location assistant](https://github.com/frostmoon-rui/GPS-Elderly-Anti-Lost) · [Electrostatic Detection](https://github.com/frostmoon-rui/electrostatic-detection) · [Fire Rescue Vehicle](https://github.com/frostmoon-rui/fire-rescue-vehicle) | Historical App Inventor, Arduino/Mixly, and ESP32-CAM project sources. |
| [Active suspension research](https://frostmoonrui.com/en/notes/active-suspension-research/) | Public note on nonlinear modeling, nominal backstepping, and sampled adaptive threshold experiments. |

The [four-language website](https://frostmoonrui.com/en/projects/) collects all project notes and links, and [project updates](https://frostmoonrui.com/en/notes/project-updates/) summarizes the latest changes.

### 🧰 Tools and practice

<p align="center">
  <img src="./assets/toolbox.svg" width="760" alt="C / C++ · MATLAB · Python · LaTeX · SQLite · Git" />
</p>

| Area | Tools and practice |
| --- | --- |
| Algorithm implementation | C / C++; pointers and memory management, recursion and iteration, numerical algorithms |
| Scientific computing | MATLAB; matrix operations, numerical solutions of ordinary differential equations, dynamical system simulation and visualization |
| Mathematical modeling | Linear algebra, differential equations, probability and statistics; error analysis and local stability analysis |
| Bots and automation | Python; asynchronous tasks, API integration, data processing, caching, and error recovery |
| Document tools | LaTeX / Beamer; equations, theorem environments, and bibliography typesetting; Word VBA macro automation |
| Supporting tools | Git, SQLite, JSON; HTML / CSS / JavaScript and PowerShell scripts |

### 🔬 Numerical computing practice

- **Numerical integration:** Implement composite rectangle, trapezoidal, and Simpson rules in C, comparing absolute error, relative error, and convergence at different step sizes.
- **Dynamical system simulation:** Solve nonlinear ordinary differential equations in MATLAB, analyze local stability using equilibria and Jacobian eigenvalues, and plot time responses and phase portraits.

### 🌌 Small steps, steady progress

<p align="center">
  <img src="./assets/activity.svg" width="900" alt="Public GitHub repositories, stars, followers, and forks; the card includes the statistics date" />
</p>

<p align="center">
  <sub>Statistics come from the public GitHub API and refresh daily. No private repositories or visitor tracking.</sub>
</p>

---

<p align="center">🌙 May every commit bring you a little closer to a life you love.</p>
