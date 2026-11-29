# R3 Code

R3 Code is an unofficial fork of [T3 Code](https://github.com/pingdotgg/t3code) that adds **Bots**: persistent agents with their own thread, memory, playbooks and schedules. It is not affiliated with, endorsed by, or maintained by T3 Tools, Inc.

Everything else is T3 Code: the same threads, projects and providers, plus T3 Connect for reaching your machine from your phone or another computer. The fork is kept in sync with T3 Code's nightly releases.

## Download (macOS)

1. Open the [latest release](https://github.com/rohit3a/r3-code-releases/releases). R3 Code ships as nightly pre-releases.
2. Download `R3-Code-<version>-arm64.dmg`.
3. Open it and drag **R3 Code** into Applications.

- **Requirements:** Apple Silicon (M-series) Macs only. There is no Intel build.
- **Signing:** builds are signed with a Developer ID and notarized by Apple, so they open without security warnings.
- **Updates:** R3 Code updates itself from this repository. It never uses T3 Code's update feed.

## Download (Linux)

1. From the same release, download `R3-Code-Nightly-x86_64.AppImage`. It runs on x64 only.
2. Run `chmod +x R3-Code-Nightly-x86_64.AppImage`, then `./R3-Code-Nightly-x86_64.AppImage`.

The AppImage updates itself the same way the Mac app does.

## Download (Windows preview: unsigned and untested)

1. From the same release, download `R3-Code-<version>-x64.exe`. It runs on x64 only.
2. Run it. The installer is not code-signed, so Windows SmartScreen warns that it is from an unknown publisher. Click **More info**, then **Run anyway**.

- **Preview:** each build passes an automated install, launch and uninstall test on Windows Server, but nobody has used it on a Windows 10 or 11 desktop yet. Please [report problems](https://github.com/rohit3a/t3code/issues).
- **Updates:** the Windows build does not update itself yet. Download each new version from this page.
- **Alongside T3 Code:** it installs as its own app, never changes your `PATH`, and leaves T3 Code's `t3` command alone.

## Alongside T3 Code

You can keep T3 Code installed. R3 Code is a separate app with its own data in `~/.r3-code` (`%USERPROFILE%\.r3-code` on Windows) and its own local port (3774), so the two never share or overwrite each other's state.

## T3 Connect

Sign in from **Settings → Sign in to T3 Connect** with your T3 Connect account. R3 Code signs in with an email code: GitHub, Google, Apple and Microsoft sign-in and passkeys aren't offered, because T3's sign-in service returns those only to the official T3 Code app.

R3 Code keeps its own T3 Connect sign-in, in its own Keychain or keyring entry ("R3 Code Safe Storage"), and never reads T3 Code's.

## What Bots add

- **Hatch:** a built-in bot that designs new bots with you. You approve each design before the bot is created.
- **Playbooks and routines:** repeatable procedures a bot can run on demand or on a schedule.
- **Memory:** each bot keeps its own notes between runs.
- **Mentions and handoffs:** @mention a bot in any thread, or hand work from one bot to another.
- **Approvals:** bots ask before acting, unless you choose otherwise.
- **Connected apps:** optionally give a bot access to apps such as GitHub or Gmail through an MCP server you connect.

Bots run on the providers you have already set up in T3 Code (for example Codex or Claude), with your own accounts.

## Contributing

Pull requests are welcome, including features and ports such as Windows. Send them to [rohit3a/t3code](https://github.com/rohit3a/t3code) against the `feat/bots-v1` branch, never to upstream T3 Code. The [contributing guide](https://github.com/rohit3a/t3code/blob/feat/bots-v1/.github/CONTRIBUTING.md) has the build steps and checks. Report R3 bugs in [rohit3a/t3code issues](https://github.com/rohit3a/t3code/issues).

## Source

The source code is at [rohit3a/t3code](https://github.com/rohit3a/t3code), on the `feat/bots-v1` branch. Each release's notes link to the exact commit it was built from. T3 Code is MIT-licensed.
