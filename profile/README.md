<h1 align="center">RoomKit</h1>

<p align="center">Conversation engines, agent tools and applications in Python and Rust.</p>

<p align="center">
  <a href="https://www.roomkit.live/">Website</a> ·
  <a href="https://www.roomkit.live/docs/">Documentation</a> ·
  <a href="https://roomkit-live.github.io/roomkit-models/">Model catalogue</a>
</p>

Build applications where people, AI agents and communication channels share a
conversation. The **room** brings their messages into one timeline, with hooks,
tools and routing to coordinate what happens next.

Use a RoomKit application, build on the Python or Rust engine, or choose the
components your own application needs.

## Applications

| Project | What it does |
| --- | --- |
| [**RoomKit Code**](https://github.com/roomkit-live/roomkit-code) | A Rust coding assistant for the terminal. Explore, plan, edit and test projects with your choice of provider, local history and configurable permissions. |
| [**RoomKit UI**](https://github.com/roomkit-live/roomkit-ui) | A desktop assistant for text, images and live voice, built with Python and PySide6. |

<a href="https://www.roomkit.live/code/">
  <img src="https://raw.githubusercontent.com/roomkit-live/roomkit-code/067bb41175b6f39aa28470b5834f2552cfe4486c/assets/screenshot.png" width="960" alt="RoomKit Code running tests and completing a plan in a demonstration project">
</a>

RoomKit Code brings together the Rust engine, shared tools and terminal interface.
[Explore Code](https://www.roomkit.live/code/) or
[read its user guide](https://github.com/roomkit-live/roomkit-code/blob/main/USER_GUIDE.md).

## Conversation engines

| Project | Start here |
| --- | --- |
| [**roomkit**](https://github.com/roomkit-live/roomkit) | The async Python framework for conversations across messaging, voice, web and AI channels. Install with `pip install roomkit`. |
| [**roomkit-rs**](https://github.com/roomkit-live/roomkit-rs) | The Rust implementation, with a deterministic core, async runtime, storage and provider adapters. Follow its README for pinned Git dependencies. |

The implementations are developed against shared
[protocol specifications and conformance scenarios](https://github.com/roomkit-live/roomkit-specs).
Their READMEs and the [documentation](https://www.roomkit.live/docs/) provide
setup instructions and runnable examples.

## Reusable components

| Project | Purpose |
| --- | --- |
| [**roomkit-tools**](https://github.com/roomkit-live/roomkit-tools) | Individually selectable agent tools in Rust, with Python bindings and optional RoomKit adapters. |
| [**roomkit-tui**](https://github.com/roomkit-live/roomkit-tui) | An embeddable terminal interface for AI conversations, with a RoomKit adapter. |
| [**roomkit-auth**](https://github.com/roomkit-live/roomkit-auth) | ChatGPT sign-in, credential storage and token renewal for local Rust applications. |
| [**roomkit-models**](https://github.com/roomkit-live/roomkit-models) | A chat model catalogue with a searchable browser and a static JSON API, maintained independently of engine releases. |
| [**roomkit-graph**](https://github.com/roomkit-live/roomkit-graph) | A Python workflow engine with serializable graphs, conditional routing, pause and resume. |
| [**roomkit-sandbox**](https://github.com/roomkit-live/roomkit-sandbox) | Command execution in containers or VMs through Docker, Kubernetes and SmolBSD backends. |

Choose components independently. Each repository documents its own supported
platforms, installation options and integration boundaries.

## Learn and contribute

- [**Documentation**](https://www.roomkit.live/docs/) — guides and API reference;
  [documentation sources](https://github.com/roomkit-live/roomkit-docs).
- [**RoomKit Skills**](https://github.com/roomkit-live/roomkit-skills) — skills for
  AI coding assistants building applications with the Python framework.
- [**Protocol specifications**](https://github.com/roomkit-live/roomkit-specs) —
  RFCs, schemas and shared conformance scenarios.
- [**Website sources**](https://github.com/roomkit-live/roomkit-website) — the
  project website and application overviews.

Start with the README and contribution guidance of the repository you want to
work on. Use its issues for bug reports and proposals.
