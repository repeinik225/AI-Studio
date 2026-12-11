# AI-Studio

A local desktop AI studio for Windows with managed language models and image generation through ComfyUI.

**Status: early development; the application is not yet ready for use.** There is currently no runnable application in this repository. The capabilities described below have not yet been implemented.

## Project direction

- A Windows 10/11 desktop application with a unified interface for local models and image generation.
- Application-managed installation and lifecycle of llama.cpp and ComfyUI; ComfyUI is the only planned image generation engine.
- Chat with local language models, portable chat history, and extensible language runtime adapters.
- File, tool, and agent workflows with permission controls; isolated code execution is considered a separate phase.
- Tracking licenses and distribution terms for third-party code, models, workflows, LoRAs, and custom nodes.

## Project boundaries

The primary mode is a local desktop application. Optional browser access from devices on the local network may be added later and will be disabled by default. If implemented, users will be able to choose whether authentication is required. Remote access over the internet is out of scope. Internal services must remain bound to loopback; only an explicitly enabled LAN-facing interface may accept local network connections.

Source code and future releases are intended for publication on GitHub. Model weights, user data, and secrets must not be committed to the repository.

## License and dependencies

The project's own code is licensed under **GNU GPL version 3 or any later version** (SPDX: `GPL-3.0-or-later`); the full version 3 text is in [LICENSE](LICENSE). Third-party components and resources may have their own terms; see [DEPENDENCIES.md](DEPENDENCIES.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
