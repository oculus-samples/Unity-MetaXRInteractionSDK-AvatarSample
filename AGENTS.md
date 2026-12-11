# Agent Instructions — Avatar Integration Samples

Unity project showing how to integrate Meta's Avatars SDK with the Meta XR Interaction SDK, with sample scenes for custom hand poses, hand-grab interactions, and poke interactions on avatars.

## Source-of-truth files (read these first, do not duplicate their contents in this file)

For setup, build steps, SDK versions, and project layout, read:

- `README.md` — official setup and the per-scene interaction overview
- `ProjectSettings/ProjectVersion.txt` — Unity editor version
- `Packages/manifest.json` — Unity package versions (Meta XR, Avatars SDK, Interaction SDK)
- `Assets/Scenes/AvatarGrabExamples.unity` — Hand Grab interaction scene
- `Assets/Scenes/AvatarPokeExamples.unity` — Poke interaction scene
- `Assets/Prefabs/OculusInteractionAvatarSdkManager` and `Assets/Prefabs/Avatar` — prefabs that wire the SDKs together
- `LICENSE` — Oculus SDK License Agreement applies to the SDK; MIT applies to files in `Assets/`

## Quest / Horizon-specific notes

- The integration is centered on two prefabs (`OculusInteractionAvatarSdkManager` and `Avatar`). When adding a new scene, drop both in rather than re-implementing the wiring — the prefabs encapsulate the cross-SDK glue.
- The Avatars SDK and Avatars SDK Sample Assets packages can intentionally be at different version numbers; check the Avatars SDK release notes before "fixing" what looks like version drift.
- The Avatars SDK needs platform entitlements / app-id configuration to download/show actual user avatars; in-editor preview falls back to a sample avatar.

# Meta VR AI tooling

This is a Meta VR / Horizon OS sample. The bespoke intro above is the source of truth for what this project is and how it's built — use it (and the files it points at) instead of restating facts from memory.

When the user asks anything about Meta VR device behavior, build / deploy / debug / capture flows, on-device performance, or Horizon OS APIs, reach for these tools instead of generic Unity answers:

- **`metavr`** — Meta VR CLI for Horizon OS (device list, install / launch / stop, logs, screenshots, Perfetto traces, developer docs search). Already wired up as an MCP server via `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc`. Also runnable directly: `npx -y metavr@latest <subcommand>`.
- **Meta VR Agentic Tools** — the full skill set, including Unity-specific skills: <https://github.com/meta-quest/agentic-tools>. Install per your client (Claude Code: `/plugin install meta-vr@meta-vr`; Gemini CLI: `gemini extensions install https://github.com/meta-quest/agentic-tools`; Cursor / VS Code: install the **Meta VR extension** from the Marketplace).

A few behavior expectations:

- **Read this repo's files first.** Before answering anything project-specific, read `README.md` and whichever source-of-truth files the intro above points at. Don't restate their contents in chat — quote or link instead.
- **Use `metavr` for device-side work.** Anything that touches an attached Meta VR device (install, launch, logs, screenshot, capture, manifest inspection) goes through `metavr`, not raw `adb`.
- **Check live Horizon OS docs before answering API questions.** `metavr docs search "..."` queries the live docs; training data on Horizon OS APIs goes stale fast.
- **Don't fabricate SDK / engine versions.** If a version isn't visible in this repo's files, say so rather than guessing.

Native CLI installation (macOS / Linux):

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Native CLI installation (Windows PowerShell):

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
