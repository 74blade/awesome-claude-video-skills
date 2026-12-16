# Security review of the listed repos

*Snapshot of the list generated 2026-12-16 (702 repos). Static review only: nothing was installed or run.*

## Result

**No repo showed signs of being malicious, so none was removed from the list.** Nothing was found that steals credentials, opens a reverse shell, mines coins, hides obfuscated payloads, or sends data to a hidden endpoint. Every pattern the scan flagged turned out to be one of: a security test that feeds `rm -rf /` to a validator, documentation, an install step from the project's own repository or a well-known installer, or a feature the user switches on and configures.

Removing entries on regex matches alone would have dropped dozens of good projects without making anyone safer, so I did not.

## What was checked

All 702 repos were cloned (shallow, no history; images, video, audio and fonts discarded; blobs over 400 KB not fetched) and every text and script file was scanned for:

- `curl | sh`, `iex`, base64-decode-and-run, long obfuscated strings, `eval` of fetched code
- reads of `~/.ssh`, `~/.aws`, `.env`, browser cookies, keychains, wallets
- uploads of environment variables or secrets; Discord, Telegram, Slack, paste and tunnel endpoints
- reverse shells, miners, destructive commands, `rm -rf` on system paths
- persistence (cron, launchd, systemd, shell profiles, run keys)
- permission bypass (`--dangerously-skip-permissions`, `bypassPermissions`)
- install hooks in `package.json`
- instructions that tell an agent to hide actions from the user

About 4,000 hits came up. I read the ones outside tests and docs, every `postinstall` script, the install scripts that pipe to a shell, and the 29 repos whose upstream grade is `caution` or `unknown`.

## Worth knowing (not a reason to remove)

| Repo | What it does | Why it is acceptable |
|---|---|---|
| artemiimillier/skill-multik, artemiimillier/cartoon-skill | `send_telegram.py` uploads the finished video to a Telegram bot | The bot and token are the user's own, set in `.env`; there is a `--dry-run` and the token is redacted from output |
| JimLiu/baocut, openclaw-easy/ViralMint, ffroliva/gflow-cli | Read browser cookies or a Google session (yt-dlp cookies, Flow) | Done on the user's machine for the download or generation they asked for; BaoCut states it keeps only the browser name |
| Denkocut/denkocut | Reads the Claude/Codex login from the system keychain | Used to call the agent CLI the user already signed in to |
| openclips/skills, Dancan254/shenghua, kamal20122012/paper-explainer, rock3r/cav and others | README offers `curl ... | bash` | The script is in the same repo on `raw.githubusercontent.com`, or is a well-known installer (uv, deno, Homebrew); still read it first |
| ayushozha/AdobePremiereProMCP, leancoderkavy/premiere-pro-mcp, hetpatel-11/Adobe_Premiere_Pro_MCP, JUNKDOGE-JOE/after-effects-mcp | Run scripts inside Adobe apps | That is the purpose of a Premiere/After Effects MCP. JUNKDOGE's AGENTS.md lets the agent click through macOS permission prompts it can operate; only use it if you want that |
| huaxialucaicaizi/opus5.5-video-skills- | Eval script runs `claude -p --permission-mode bypassPermissions` | Only in an optional cross-agent eval harness; the repo has 1 star, no description and is the weakest entry on the list |

## Limits

- This is a pattern scan plus manual reading, not a full audit. A well-hidden payload in a large repo (OpenMontage has about 2,100 files) could be missed.
- Repos change daily; a clean result today says nothing about next week's commit.
- Skills run with your agent's permissions. Before installing any of them, read `SKILL.md` and the install script, prefer pinned versions, and run unknown ones in a sandbox or a throwaway folder.
