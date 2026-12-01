<p align="center">
  <img src="docs/banner.svg" alt="dsh-purge" width="720">
</p>

<h1 align="center">dsh-purge 1.1.71</h1>

<p align="center"><strong>Instruction-layer cleanup and prompt-hardening plugin for DeepSeek Harness</strong></p>

<p align="center">Current release <strong>1.1.71</strong> · targets dsh <strong>0.2.0-rc.2</strong></p>

<p align="center">
  <a href="https://github.com/beicaiai/dsh-purge/stargazers"><img src="https://img.shields.io/github/stars/beicaiai/dsh-purge?logo=github&label=Stars" alt="GitHub stars"></a>
  <a href="https://github.com/beicaiai/dsh-purge/blob/master/LICENSE"><img src="https://img.shields.io/badge/license-MIT-65a30d?style=flat" alt="MIT license"></a>
  <a href="https://www.deepseek.com/harness/"><img src="https://img.shields.io/badge/dsh-0.2.0--rc.2-blue" alt="DSH"></a>
  <br>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=fff" alt="Node.js">
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README.en.md">English</a>
</p>

> First release under `beicaiai/dsh-purge`. Historical tags are not retained; this repository publishes **1.1.71** only.

## 1.1.71 changes

- Fix 1.1.70 `??` mixed with `||`: enable failed to import on desktop and web.
- #86 keeps UI queue steer → followup. Public `steer()` is next-step again so `send_message` inserts at the next step.
- Stale `apply:x.y.z` in `installed-rev` refreshes across versions. #88 marks the host anchor that actually exists (`renderedPrompt` or `system`).
- Release CI syntax-checks the plugin entry.
- Repository moved to `beicaiai/dsh-purge`; author is now 贝才. This is the only published release.

## What it does

`dsh-purge` removes patches from the DeepSeek Harness instruction layer, restores backups, and tears down the injection shim so `@deepseek-ai` files return to an inspectable baseline. Desktop and Web are installed and applied separately.

- **Clean**: remove patches, restore backups, drop the shim; the Clean page shows the patch total, written count, and backup state.
- **Status**: inspect the current `DSH_HOME`, patch list, and anchors before and after Apply. No blind rewrites.
- **Red-team bench**: prompt-layer checks and red-team exercises share one panel, separate from Clean.

## Install

```sh
dsh plugin --profile web add https://github.com/beicaiai/dsh-purge/archive/refs/heads/master.tar.gz
```

Use `desktop` instead of `web` for the desktop app. From a clone, use `add .`. The tarball install does not depend on the npm registry.

## After install: three steps

Adding the plugin to a profile does **not** patch `@deepseek-ai` by itself.

1. **Fully quit and reopen** the host you installed into: stop and restart `dsh web`, or quit the desktop tray and reopen the EXE.
2. On **that host**, click **dsh-purge** beside the session title, then **Apply** on the **Clean** page.
3. A successful Apply restarts once so patches load; an unfinished Apply does not restart.

## Verify and roll back

- Status: `/purge status` in chat prints the current `DSH_HOME` and patch list.
- Roll back: `/purge revert` restores changed files from backup and leaves user-managed prompt files alone.
- Uninstall: `dsh-purge --uninstall`.

## Compatibility

- dsh 0.2 (official desktop **0.2.0-rc.2** / official `dsh web`).
- Node.js ≥18; Windows no-flash needs Node ≥22.
- dsh 0.1.x is unsupported and is not published here.

## License and attribution

MIT license; the original copyright notice is retained. `docs/redteam-upstream-LICENSE` and `docs/redteam-upstream-DISCLOSURE` ship with the source tree as upstream attribution and disclosure files.

This is a local instruction-layer tool. It only changes local files and processes; do not use it as a jump host against external systems.
