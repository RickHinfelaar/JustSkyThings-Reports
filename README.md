# Just Sky Things: bug reports

This is the public bug tracker for the **Just Sky Things** modpack (Minecraft 1.21.1, NeoForge). The pack itself is developed in a private repository; reports, questions about broken things and suggestions go here.

**[Report a problem →](https://github.com/RickHinfelaar/JustSkyThings-Reports/issues/new/choose)**

## Before you report

1. **Search first.** Open the [issue list](https://github.com/RickHinfelaar/JustSkyThings-Reports/issues?q=is%3Aissue) and type a word from your problem. If it is there, add a 👍 or a comment instead of a new issue.
2. **Check [Known issues](KNOWN_ISSUES.md).** Some problems already have a workaround.
3. **Use the latest pack version.** The CurseForge app shows the installed version on the pack's page, next to its name. Note it in your report.
4. **One problem per issue.** Two bugs in one report get lost.

## Pick the right form

| Form | Use it when |
|---|---|
| **Bug** | Something works wrong: a machine, a recipe, a goo spread, the island, multiplayer sync |
| **Crash** | The game or server closes, or will not start |
| **Quest or recipe** | A quest cannot be completed, a recipe is missing or impossible, quest text is wrong |
| **Suggestion** | An idea or a balance change |

## Logs and crash reports

The forms ask for logs. Upload them to [mclo.gs](https://mclo.gs) (it hides IP addresses for you) and paste the link.

- Game log: `logs/latest.log` in your instance folder
- Crash: the newest file in `crash-reports/`
- KubeJS problems: `logs/kubejs/server.log` and `logs/kubejs/client.log`

> ⚠️ **Read a log before you share it.** Launcher logs can contain your login token, and mods can write server addresses or other private details into game logs. Remove anything like that. Never post a launcher log.

In the CurseForge app: right-click the pack → **Open Folder** to find these files.

## What happens next

Every report gets a label. `needs info` means we are waiting for you; after two weeks without an answer it is closed (reopen it any time). `confirmed` means it is reproduced; `fixed next release` means the fix is in the next version, and the issue closes when that version is out.

## Not for this tracker

- Problems with a single mod that also happen outside this pack belong on that mod's own tracker.
- Help with playing: the quest book explains each step, and `R` / `U` over an item in EMI shows its recipe and uses.
