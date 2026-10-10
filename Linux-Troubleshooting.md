# Linux Troubleshooting

This page explains how to collect diagnostic information when something goes wrong with the Story of Alicia Launcher or Alicia on Linux.

For common problems and solutions, check [[Known Issues]] first.

## Launcher Log

If something goes wrong, reproduce the issue if possible and select **Show Log** from the launcher's hamburger menu.

The launcher log records information about your system, the selected Wine or Proton runtime, and the launch process. For many issues, this is enough to identify what happened.

## Diagnostic Mode

If the launcher log isn't enough, enable **Diagnostic Mode** in the launcher settings.

![Diagnostic Mode](images/enable-diagnostic-mode.png)

Diagnostic Mode can create a separate run containing:

| File | What it contains |
|---|---|
| `wine.log` | Wine debug output and launch messages |
| `steam-*.log` | Additional Proton debug output when using Proton through UMU |
| `alicia.log` | Alicia's own diagnostic output from the log injector |
| `timeline.jsonl` | Events recorded during game startup and execution |
| `summary.txt` | A summary of the diagnostic run |

Not every file is present in every run. In particular, Proton's `steam-*.log` is generated for Proton diagnostic sessions, while regular Wine does not use it.

Enable Diagnostic Mode, reproduce the problem, then turn it off again. Extra logging can affect performance and generate large files.

## Collecting Linux Diagnostics

If more information is needed, you can download and run the Linux diagnostic collector directly from GitHub. You don't need to clone the repository.

Copy and paste this into a terminal:

```bash
mkdir -p "$HOME/soa-diagnostics-tools" &&
cd "$HOME/soa-diagnostics-tools" &&
curl -fL --retry 3 -o collect-linux.sh https://raw.githubusercontent.com/Story-Of-Alicia/soa-launcher-qt/main/tools/diagnostics/collect-linux.sh &&
curl -fL --retry 3 -o soa-log-analyze.py https://raw.githubusercontent.com/Story-Of-Alicia/soa-launcher-qt/main/tools/diagnostics/soa-log-analyze.py &&
bash collect-linux.sh
```

The collector gathers available launcher and game logs, system details, and Wine or Proton diagnostics. It analyzes the newest suitable run and compares the timelines of recent launches.

When finished, it prints the location of a `.tar.gz` archive, usually in your home folder. This is the file to attach if someone asks for a full diagnostic bundle.

The command requires `curl` and uses Python 3 for the log analysis. It downloads the latest scripts from the project's `main` branch each time you run it.

For more details, see the [Diagnostics README](https://github.com/Story-Of-Alicia/soa-launcher-qt/blob/main/tools/diagnostics/README.md).

## Reporting a Problem

Report launcher issues on [GitHub](https://github.com/Story-Of-Alicia/soa-launcher-qt/issues) or in the Story of Alicia Discord:

- [Join the Story of Alicia Discord](https://discord.gg/storyofalicia)
- [1.0 Playtest](https://discord.com/channels/1279109775119876106/1439739136134221935)
- [1.0 bug forum](https://discord.com/channels/1279109775119876106/1437137259387158589)

Describe what happened, how to reproduce it, and whether it started after changing your launcher, Wine, or Proton settings. Include the launcher log, or the diagnostic archive if requested.

**Before sharing:** Logs and archives may contain file paths, usernames, or authentication information. The collector attempts to redact sensitive values, but this is not guaranteed. Review the archive before uploading it publicly.
