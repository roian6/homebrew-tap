# Health Bridge for AI

Install the [Health Bridge receiver and CLI](https://healthbridge.chanhyo.dev/) on Apple silicon Macs or Linux (x86-64 and ARM64). The receiver keeps synced Apple Health data in a local database.

## Install

```sh
brew tap roian6/tap
brew trust --formula roian6/tap/health-bridge
brew install roian6/tap/health-bridge
health-bridge --version
health-bridge setup
```

If your Homebrew version predates `brew trust`, skip that line. Homebrew installs Python 3.13 and Node.js for the guided screens. The CLI includes the interface files. No separate JavaScript install is needed.

Run `health-bridge doctor --json` to check your installation. See the [1.4.0 guide](https://github.com/roian6/apple-health-ai-bridge/blob/receiver-v1.4.0/docs/receiver-v1.4.0.md) for pairing, upgrades and backups.

## Update or remove

```sh
brew update
brew upgrade roian6/tap/health-bridge
```

If you set up a background receiver, run `health-bridge uninstall` first to review what to keep. Then remove the package.

```sh
brew uninstall roian6/tap/health-bridge
brew untap roian6/tap
```

## Package sources

The formula installs the [published Python wheel](https://pypi.org/project/apple-health-ai-bridge/1.4.0/) in a private virtual environment. Homebrew checks the SHA-256 of the wheel and each runtime dependency from the [release lockfile](https://github.com/roian6/apple-health-ai-bridge/blob/receiver-v1.4.0/uv.lock). The pinned cryptography release has no Intel Mac wheel.
