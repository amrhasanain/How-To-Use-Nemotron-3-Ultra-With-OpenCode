# Run NVIDIA Nemotron 3 Ultra with OpenCode

[![OpenCode Desktop](https://img.shields.io/badge/OpenCode-Desktop-7c5cff?logo=windowsterminal&logoColor=white)](https://opencode.ai/desktop)
[![Windows](https://img.shields.io/badge/Windows-supported-0078D4?logo=windows&logoColor=white)](https://opencode.ai/desktop)
[![macOS](https://img.shields.io/badge/macOS-supported-111111?logo=apple&logoColor=white)](https://opencode.ai/desktop)
[![Linux](https://img.shields.io/badge/Linux-supported-FCC624?logo=linux&logoColor=111111)](https://opencode.ai/desktop)
[![NVIDIA NIM](https://img.shields.io/badge/NVIDIA-NIM-76B900?logo=nvidia&logoColor=white)](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b)

A cross-platform walkthrough for installing OpenCode, connecting NVIDIA Build, and running `nvidia/nemotron-3-ultra-550b-a55b` on Windows, macOS, or Linux.

> **What you need:** OpenCode Desktop or CLI, an NVIDIA Build account, and an API key with access to the model. NVIDIA hosts an OpenAI-compatible API at `https://integrate.api.nvidia.com/v1`. Availability, quotas, and terms can vary by account; check the model page.

## Contents

- [1. Install OpenCode Desktop](#1-install-opencode-desktop)
- [2. Create an NVIDIA API key](#2-create-an-nvidia-api-key)
- [3. Create the OpenCode config](#3-create-the-opencode-config)
- [4. Add the NVIDIA provider and model](#4-add-the-nvidia-provider-and-model)
- [5. Launch OpenCode and select Nemotron](#5-launch-opencode-and-select-nemotron)
- [6. Try a coding task](#6-try-a-coding-task)
- [7. Optional: install and run the CLI](#7-optional-install-and-run-the-cli)
- [Troubleshooting](#troubleshooting)

## 1. Install OpenCode
**You can install OpenCode Desktop or OpenCode Terminal**
### OpenCode Terminal:
with npm:
```powershell
npm install -g @opencode/cli
```

with curl on Linux or macOS:
```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

### OpenCode Desktop

Download the installer for your operating system from the [official OpenCode Desktop page](https://opencode.ai/desktop):

| Operating system | Choose |
| --- | --- |
| Windows | **Windows (x64)** for most PCs, or **Windows (ARM64)** for ARM devices |
| macOS | **Apple Silicon** for M-series Macs, or **Intel** for Intel Macs |
| Linux | Choose a `.deb`, `.rpm`, or AppImage package that matches your distribution and CPU architecture |

Run the downloaded installer or package and launch **OpenCode**. OpenCode Desktop is optional; you can use the CLI instead.

## 2. Create an NVIDIA API key

1. Sign in to [NVIDIA Build’s Nemotron 3 Ultra page](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b).
2. Choose **Generate API Key** (the exact button label may change) and copy the key.
3. Keep it private. Anyone with the key may be able to use your NVIDIA API access.

## 3. Create the OpenCode config

OpenCode reads the user config from `~/.config/opencode/opencode.json` on macOS and Linux. On Windows, use `%USERPROFILE%\.config\opencode\opencode.json`.

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode"
notepad "$env:USERPROFILE\.config\opencode\opencode.json"
```

If Notepad asks to create the file, choose **Yes**. Ensure the filename is `opencode.json`, not `opencode.json.txt`.

### macOS or Linux

```sh
mkdir -p ~/.config/opencode
nano ~/.config/opencode/opencode.json
```

You can use another text editor instead of `nano`. Save and close the editor when done.

## 4. Add the NVIDIA provider and model

Paste this configuration into `opencode.json`. Replace the placeholder with your NVIDIA API key, then save the file.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "nvidia/nemotron",
  "providers": {
    "nvidia": {
      "name": "NVIDIA",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://integrate.api.nvidia.com/v1",
        "apiKey": "PASTE_YOUR_NVIDIA_API_KEY_HERE"
      },
      "models": {
        "nemotron": {
          "name": "Nemotron 3 Ultra 550B",
          "modelID": "nvidia/nemotron-3-ultra-550b-a55b",
          "limit": {
            "context": 1000000,
            "output": 32768
          },
          "capabilities": {
            "tools": true,
            "input": ["text"],
            "output": ["text"]
          }
        }
      }
    }
  }
}
```

This puts the API key directly in JSON. The file is plain text, so do not share it, publish it, or commit it to a Git repository. A safer option that still avoids environment variables is to save the key in a separate file and use OpenCode’s `{file:...}` substitution. For example, change the `apiKey` value to `"{file:~/.secrets/nvidia-api-key}"` and store only the key in that separate file. OpenCode documents [file and environment variable substitution](https://opencode.ai/docs/config/).

The configured model ID is the NVIDIA API model name. OpenCode’s local selector name is `nvidia/nemotron`.

## 5. Launch OpenCode and select Nemotron

1. Quit and reopen OpenCode so it reloads the config.
2. Open the project folder you want OpenCode to work in.
3. Select **NVIDIA → Nemotron 3 Ultra 550B** in the model picker. In the CLI, use `/models` and select `nvidia/nemotron`.
4. Start a session and send a prompt.

## 6. Try a coding task

Try this prompt in a project session:

> Build a small Python expense tracker that runs in the terminal. Let me add expenses with a description, amount, and date; list all expenses; show the total spent per month; and delete an expense by ID. Store the data in a JSON file. Handle invalid input, include a few example commands, and explain how to run it.

OpenCode works inside the project folder you opened. Review the edits and approve commands when prompted.

## 7. Optional: install and run the CLI

Follow the latest platform-specific instructions in the [official OpenCode install docs](https://opencode.ai/docs/). The docs currently offer npm installation on supported platforms:

```sh
npm install -g @opencode/cli
```

On macOS or Linux, the official shell installer is also available:

```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

Windows package managers are not supported by the official installer; use the Windows standalone binary from the [OpenCode download page](https://opencode.ai/docs/) or the supported npm method.

Open a terminal in your project folder and start OpenCode:

```sh
cd path/to/your/project
opencode
```

Inside the OpenCode TUI, type `/models`, select `nvidia/nemotron`, enter your prompt, and press **Enter**. The user config is shared with the desktop app.

## Troubleshooting

### Nemotron does not appear in the model list

- Confirm the file is named `opencode.json` and is in the user config folder for your OS.
- Check the JSON syntax: double quotes, commas between properties, and matching braces.
- Restart OpenCode after saving the file.
- Confirm `modelID` is exactly `nvidia/nemotron-3-ultra-550b-a55b`.

### Authentication or 401 error

- Confirm the key is complete and has no extra spaces.
- Verify the key is active and your NVIDIA Build account has access to the model.
- If your OpenCode version ignores `settings.apiKey`, use OpenCode’s provider connection flow or the documented credential configuration for your installed version. See [OpenCode provider docs](https://opencode.ai/docs/providers/).

### Request fails or times out

Check the NVIDIA model page for endpoint availability, quotas, and account access. The [NVIDIA API reference](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b/apireference) documents the chat completions endpoint and request parameters.

## Official references

- [OpenCode Desktop downloads](https://opencode.ai/desktop)
- [OpenCode installation docs](https://opencode.ai/docs/)
- [OpenCode configuration and provider docs](https://opencode.ai/docs/providers/)
- [NVIDIA Nemotron 3 Ultra model page](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b)
- [NVIDIA Nemotron 3 Ultra API reference](https://build.nvidia.com/nvidia/nemotron-3-ultra-550b-a55b/apireference)
