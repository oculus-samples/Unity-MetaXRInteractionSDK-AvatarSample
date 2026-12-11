![Avatar Samples Banner](./Media/AvatarsHumanSkinDefault.gif "Avatar Integration Samples")

# Avatar Integration Samples

The Avatar Integration sample project contains sample scenes demonstrating the integration of Meta's [Avatars SDK](https://developer.oculus.com/documentation/unity/meta-avatars-overview/) with the [Meta XR Interaction SDK](https://developer.oculus.com/documentation/unity/unity-isdk-interaction-sdk-overview/). These samples provide practical examples of creating custom hand poses and object interactions. The integration is handled by two new prefabs, **OculusInteractionAvatarSdkManager** and **Avatar**. You can find them in the **Assets/Prefabs** folder in Unity once you complete the **Getting started** section.


## Licenses
The **Oculus Integration** package is released under the [Oculus SDK License Agreement](https://developer.oculus.com/licenses/oculussdk).
The MIT licence applies to the files and assets in the **Assets/** folder.
Otherwise, if an individual file does not indicate which license it is subject to, then the Oculus License applies.

## Getting started

1. Clone this repo using either the green "Code" button above or this command in the terminal.
    ```sh
    git clone https://github.com/oculus-samples/Unity-MetaXRInteractionSDK-AvatarSample.git
    ```

    The repo is cloned to your computer. This may take a couple minutes depending on your internet speed.

1. In Unity Hub, click **Add** > **Add Project from Disk** and select the **Unity-MetaXRInteractionSDK-AvatarSample** folder on your machine.

1. Open the project in Unity version 2022.3.11f1 or newer, then load the [Assets/Scenes/AvatarGrabExamples](Assets/Scenes/AvatarGrabExamples.unity) or [Assets/Scenes/AvatarPokeExamples](Assets/Scenes/AvatarPokeExamples.unity) scenes.

## Interactions

The project contains two sample scenes that showcase different interactions implemented with the Interaction SDK and integrated with Avatars.
* AvatarGrabExamples - Demonstrates "Hand Grab" interactions with Avatars.
* AvatarPokeExamples - Demonstrates "Poke" interactions with Avatars.

For information about the individual SDKs, see the [Interaction SDK documentation](https://developer.oculus.com/documentation/unity/unity-isdk-interaction-sdk-overview/) and the [Avatars SDK documentation](https://developer.oculus.com/documentation/unity/meta-avatars-overview/).

## Meta VR AI tooling

This repo is wired up for Meta VR AI tooling — `AGENTS.md`, `.vscode/extensions.json`, `.mcp.json`, `.cursor/rules/`, and a few client-specific dotfiles surface the **Meta VR extension** for VS Code/Cursor, the `metavr` MCP server, and the Meta VR skill set automatically.

Full toolchain, including Unity skills and per-client install instructions: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools).

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
