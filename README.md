![Tierload](docs/cover.svg)

# Tierload

**Run big open models on the hardware you already own.** Tierload spreads a model across your GPU, RAM and SSD, so models larger than your graphics memory still run on an ordinary Mac or PC.

## How it fits a big model on a small machine

Most large open models are sparse: they are split into many small "experts", and only a few activate for each token. Tierload keeps the shared layers and the most used experts in GPU memory, the next most used in system RAM, and streams the rest from your SSD when needed.

- **Streaming is read-only**, so it does not wear out your SSD, and it bypasses the operating system's swap so your computer stays responsive.
- **Kernels are tuned on your own chip** when you download a model.
- **Runs on Apple Silicon, NVIDIA, AMD, Intel or CPU only**, on macOS, Linux and Windows, as a desktop app, a headless CLI or a Docker container.
- **Works with your agents**: one click for Claude Code, Codex, OpenCode, Cline and others, and an OpenAI-compatible API for anything else.
- **Private by default.** Prompts, files and models stay on your machine; no API keys and no internet once a model is downloaded.

## Install

Tierload is built from this repository. Until our own releases are published, use the upstream installers (same code base, original branding):

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
```

```powershell
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

Read any install script before you run it. To build from source, follow [CONTRIBUTING.md](CONTRIBUTING.md).

## Part of Black Star

Tierload is one of the Black Star open tools, alongside [Deepcore](https://github.com/kozimateo/Strata) and [Convoy](https://github.com/kozimateo/orca).

## License

Apache 2.0. Based on Magnitude; see [LICENSE](LICENSE). This README and the cover were changed in December 2026; the code is unchanged.
