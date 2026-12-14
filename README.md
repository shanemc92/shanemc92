<div align="center">

# 🛠️ Shane's Toolbox

**IT, cybersecurity and finance tools built to automate repetitive tasks and streamline daily workflows.**

*These are privacy-first, so there are no analytics anywhere and I have no idea if anyone uses them. If you find one useful, I'd love to hear about it: [shane.00bc2@passmail.com](mailto:shane.00bc2@passmail.com)*

*And if one has saved you some time and you feel like saying thanks, you can [buy me a coffee](https://buymeacoffee.com/01fsslj4kk) ☕ - entirely optional, never expected.*

</div>

Working in IT and cybersecurity, mostly hands-on with security operations, infrastructure, and automation. What's here is a combination of scripts and apps I've built along the way to cut down on manual work and keep my daily routine moving.

> Common thread across most of these: no build step, minimal dependencies, everything running from a single file where possible.

<div align="center">

[![Static Badge](https://img.shields.io/badge/no%20build%20step-brightgreen)](#)
[![Static Badge](https://img.shields.io/badge/single%20file-blue)](#)
[![Static Badge](https://img.shields.io/badge/minimal%20deps-lightgrey)](#)
[![Demos](https://img.shields.io/badge/demos-sws.gltch.pro-orange)](https://sws.gltch.pro)

</div>

---

## 🧰 Tools

<table>
<tr><th width="220">Tool</th><th>What it does</th></tr>
<tr><td>🗓️ <b><a href="https://github.com/shanemc92/time-pilot">time&#8209;pilot</a></b></td><td>Self-hosted task board, day planner, single timer, and timesheet exporter for multiple users</td></tr>
<tr><td>📝 <b><a href="https://github.com/shanemc92/notepad--">notepad&#8209;&#8209;</a></b></td><td>Single-file, client-side notepad and code editor that installs as an app - tabs, syntax highlighting, a Markdown editor with live preview, a regex lab, diff and split view, and a pile of text transforms; notes stay in your browser unless you choose to share one</td></tr>
<tr><td>🧭 <b><a href="https://github.com/shanemc92/way-point">way&#8209;point</a></b></td><td>Single-file, client-side holiday itinerary builder - build a trip day by day, save it as JSON, load it back to edit, and export a themed, script-free HTML page or Markdown file for printing</td></tr>
<tr><td>🏋️ <b><a href="https://github.com/shanemc92/rep-step">rep&#8209;step</a></b></td><td>Single-file, client-side workout planner - build a workout as a comic strip of stick figures from a library of 183 exercises, pose each figure by dragging its joints, and print it to PDF for the wall</td></tr>
<tr><td>✒️ <b><a href="https://github.com/shanemc92/ink-trace">ink&#8209;trace</a></b></td><td>Single-file, client-side image tracer - turn a PNG or JPG into a clean colour or black and white SVG, then touch it up in a small vector editor or make pixel art; images never leave your browser</td></tr>
<tr><td>🖼️ <b><a href="https://github.com/shanemc92/wall-craft">wall&#8209;craft</a></b></td><td>Single-file, client-side wallpaper maker - crop an image to a ratio or build a collage from several, then export at an exact screen resolution. Content-aware fill for empty bars and a spot heal brush; images never leave your browser</td></tr>
<tr><td>📋 <b><a href="https://github.com/shanemc92/change-manager">change&#8209;manager</a></b></td><td>In-browser tool for building and reusing IT change request templates (reason, steps, test plan, risks, backup plan, expected results)</td></tr>
<tr><td>🗃️ <b><a href="https://github.com/shanemc92/data-wrangler">data&#8209;wrangler</a></b></td><td>Paste or drop CSV, TSV, any delimiter, fixed width columns, JSON or JSON lines, Markdown tables or key=value log lines, run them through a list of steps, and export</td></tr>
<tr><td>🔔 <b><a href="https://github.com/shanemc92/ntfy-reminders">ntfy&#8209;reminders</a></b></td><td>Self-hosted notification scheduler for <a href="https://ntfy.sh">ntfy</a>, with one-time and recurring reminders dispatched via cron</td></tr>
<tr><td>📰 <b><a href="https://github.com/shanemc92/daily-brief">daily&#8209;brief</a></b></td><td>Self-hosted Docker tool that turns your RSS feeds into a ranked, de-duplicated, newspaper-style HTML report. A small local <a href="https://ollama.com">Ollama</a> model decides what is worth reading, and a link to the report is pushed to your phone via <a href="https://ntfy.sh">ntfy</a>; nothing leaves your network except the feed fetches and your own ntfy post</td></tr>
<tr><td>⛩️ <b><a href="https://github.com/shanemc92/gate-remote">gate&#8209;remote</a></b></td><td>Flask app that triggers a Raspberry Pi GPIO relay to toggle a physical gate remote - daily schedule, optional RTSP camera view, ntfy push on each toggle</td></tr>
<tr><td>⌨️ <b><a href="https://github.com/shanemc92/ahk-forge">ahk&#8209;forge</a></b></td><td>Single-file, client-side AutoHotkey v2 script builder - build hotkeys, hotstrings and startup actions from forms, with the official docs help for every parameter, a searchable reference, and a script that updates as you type; nothing leaves your browser</td></tr>
</table>

## 🛡️ Security

<table>
<tr><th width="220">Tool</th><th>What it does</th></tr>
<tr><td>🔑 <b><a href="https://github.com/shanemc92/password-generator">password&#8209;generator</a></b></td><td>Client-side password generator with theming and secure one-time sharing via scrt.link</td></tr>
<tr><td>🔃 <b><a href="https://github.com/shanemc92/flow-state">flow&#8209;state</a></b></td><td>Build a process as a flowchart, get a runbook out of it, then follow it step by step when it matters. Plus a plain incident timeline for the days nothing goes to plan</td></tr>
<tr><td>🗝️ <b><a href="https://github.com/shanemc92/back-stop">back&#8209;stop</a></b></td><td>Single-file browser vault for account recovery codes - AES-256-GCM under a PBKDF2 passphrase, exports an encrypted file, and prints a plain code sheet, an encrypted QR backup and a break-glass key card. Offline Python recovery script included</td></tr>
<tr><td>🛡️ <b><a href="https://github.com/shanemc92/security-assessment">security&#8209;assessment</a></b></td><td>Static HTML toolkit for running security maturity assessments (NIST CSF / CIS) and generating a client-ready report - no backend required</td></tr>
<tr><td>☕ <b><a href="https://github.com/shanemc92/cyber-barista">cyber&#8209;barista</a></b></td><td>Minimal client-side text encoding/decoding tool, zero dependencies - build recipes, export/import them, basic encryption functions</td></tr>
<tr><td>🔐 <b><a href="https://github.com/shanemc92/cert-tool">cert&#8209;tool</a></b></td><td>Single-file certificate/key toolkit, fully client-side, no server or dependencies</td></tr>
<tr><td>🧽 <b><a href="https://github.com/shanemc92/scrub-adub">scrub&#8209;adub</a></b></td><td>Reversible PII redaction that runs entirely client-side - strip PII/secrets before pasting into an LLM, then decode the response back to real values</td></tr>
<tr><td>🕵️ <b><a href="https://github.com/shanemc92/steg-lab">steg&#8209;lab</a></b></td><td>Tool to hide a message in the pixels of a PNG image. You can share the image and the recipient can use the decode tab to pull the message back out.</td></tr>
</table>

## 📚 Study tooling

<table>
<tr><th width="220">Tool</th><th>What it does</th></tr>
<tr><td>📖 <b><a href="https://github.com/shanemc92/markdown-portal">markdown&#8209;portal</a></b></td><td>Single-file Markdown viewer with custom theming, collapsible sidebar navigation, full-text search across all loaded notes, syntax-highlighted code blocks and table rendering, so revision notes and study guides stay usable and readable fully offline</td></tr>
<tr><td>🗂️ <b><a href="https://github.com/shanemc92/mcq-portal">mcq&#8209;portal</a></b></td><td>Offline MCQ flashcard player for exam prep - load your own question banks in JSON, shuffle questions and answer order, track scores per attempt, flag weak topics for review, and revise without needing a network connection or an app store</td></tr>
</table>

## 💰 Finance

<table>
<tr><th width="220">Tool</th><th>What it does</th></tr>
<tr><td>💰 <b><a href="https://github.com/shanemc92/penny-keeper">penny&#8209;keeper</a></b></td><td>Personal finance workbook that runs entirely in your browser. Budgeting, loan amortisation, bank statement vs budget tracking, savings projections, maternity calculator electricity cost comparison and historical bill logs.</td></tr>
<tr><td>📊 <b><a href="https://github.com/shanemc92/budget-tracker">budget&#8209;tracker</a></b></td><td>Budget tracker for projects - plan what each line item should cost, log what it actually cost, see how far ahead or behind you are</td></tr>
</table>

## 🎮 Games

<table>
<tr><th width="220">Game</th><th>What it does</th></tr>
<tr><td>🚨 <b><a href="https://github.com/shanemc92/break-glass">break&#8209;glass</a></b></td><td>A cyber incident response tabletop simulator. You're the lead responder - choose the right actions to resolve the incident while minimising damage.</td></tr>
<tr><td>⚖️ <b><a href="https://github.com/shanemc92/thirteen-clauses">thirteen&#8209;clauses</a></b></td><td>A text-based dungeon crawler about binding arbitration. Thirteen floors, a clause for every one. Plays in a terminal or in a browser - the browser version runs the same Python as the terminal version, compiled to WebAssembly, entirely in your tab.</td></tr>
<tr><td>🚩 <b><a href="https://github.com/shanemc92/ninefold-ctf">ninefold&#8209;ctf</a></b></td><td>Nine compartments stand between you and the flag. Each one is a different physical trick - nothing is explained up front, and nothing about how a compartment works is visible in the page source until you've opened it.</td></tr>
<tr><td>🕹️ <b><a href="https://github.com/shanemc92/gltch-arcade">gltch&#8209;arcade</a></b></td><td>A neon, 80s-style arcade cabinet in a single HTML file - 72 games, puzzles, toys and oracles with CRT fuzz and synthesised sound, a shareable link for each one, and nothing sent anywhere; it works offline</td></tr>
<tr><td>🧸 <b><a href="https://github.com/shanemc92/toddler-arcade">toddler&#8209;arcade</a></b></td><td>Calm little games for small people in a single HTML file - 68 games for letters, phonics, numbers, colours, shapes, feelings, music, gentle play, first science and building, built for a three-year-old. Nothing is timed, nothing ever says "wrong", and nothing is sent anywhere; it works offline</td></tr>
<tr><td>🚂 <b><a href="https://github.com/shanemc92/dcc-iron-tangle">dcc&#8209;iron&#8209;tangle</a></b></td><td>Single-file, client-side spoiler-gated 3D map of the Iron Tangle, the train network on floor 4 of Dungeon Crawler Carl book 3 - set the chapter you have read up to and it shows only what the book has revealed by then, with a route player, notes and a continuity check; an unofficial fan project that works offline and sends nothing anywhere</td></tr>
<tr><td>☣️ <b><a href="https://github.com/shanemc92/vulnpocalypse">vulnpocalypse</a></b></td><td>A hard, single-file card game about vulnerability triage - twelve Patch Tuesdays of real 2026 CVEs, too few analysts, and only the cards you drew. Scan, get threat intel, patch, virtual patch or isolate before attackers roll against whatever is still open; runs are seeded so you can compare them, the odds are simulated for play, and nothing is sent anywhere</td></tr>
</table>

## 🖥️ Server scripts

<table>
<tr><th width="220">Script</th><th>What it does</th></tr>
<tr><td>🔒 <b><a href="https://github.com/shanemc92/debian-harden">debian&#8209;harden</a></b></td><td>Interactive hardening script for Debian-based systems - sudo user/SSH key setup, sshd hardening, UFW + fail2ban, optional sysctl network hardening, unattended-upgrades and automatic clean-up, all from a handful of prompts</td></tr>
<tr><td>📈 <b><a href="https://github.com/shanemc92/motd-stats">motd&#8209;stats</a></b></td><td>Login banner showing server stats at a glance: failed systemd units, reboot-required flag, fail2ban bans, last apt update, swap usage</td></tr>
<tr><td>🪟 <b><a href="https://github.com/shanemc92/powershell-automate">powershell&#8209;automate</a></b></td><td>Windows script scheduler platform with a central shared function library - email notifications, full transcript logging, log rotation, daily health check emails, script integrity monitoring, task scheduler management, and centralised credential management for AD and EntraID cert scripts</td></tr>
</table>

## 🕰️ Older work

🎓 **[remobix-v2](https://github.com/shanemc92/remobix-v2)** - a rebuild of an old college thesis project: an emoji-grid graphical password scheme that reshuffles and re-tokenises on every request.

---

## 🚀 Demos

Live demos of most of these apps are available at **[sws.gltch.pro](https://sws.gltch.pro)**, and via GitHub Pages on each individual repo.

## 🐛 Feedback

Found a bug or have a feature idea? Open an issue on the relevant repo's Issues tab, or email me at [shane.00bc2@passmail.com](mailto:shane.00bc2@passmail.com).

## ☕ Support

I'm posting everything here for free, but if you like these tools and want to help with development and hosting costs:

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=☕&slug=01fsslj4kk&button_colour=FFDD00&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/01fsslj4kk)
