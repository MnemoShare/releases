# MnemoShare CLI Releases

Manual download binaries for the MnemoShare CLI (`mnemocli`).

## Download

Download the appropriate binary for your platform from the [Releases](https://github.com/MnemoShare/releases/releases) page.

### Available Platforms

| Platform | Architecture | Filename |
|----------|--------------|----------|
| **macOS** | Apple Silicon (M1/M2/M3) | `mnemocli_darwin_arm64.tar.gz` |
| **macOS** | Intel | `mnemocli_darwin_amd64.tar.gz` |
| **Linux** | x86_64 | `mnemocli_linux_amd64.tar.gz` |
| **Linux** | ARM64 | `mnemocli_linux_arm64.tar.gz` |
| **Windows** | x86_64 | `mnemocli_windows_amd64.zip` |

## Installation

### macOS / Linux

```bash
# Download and extract (replace VERSION and PLATFORM)
curl -LO https://github.com/MnemoShare/releases/releases/download/v0.4.0/mnemocli_darwin_arm64.tar.gz
tar -xzf mnemocli_darwin_arm64.tar.gz
chmod +x mnemocli

# Move to PATH
sudo mv mnemocli /usr/local/bin/

# Verify installation
mnemocli version
```

### Windows

1. Download `mnemocli_windows_amd64.zip` from the releases page
2. Extract the ZIP file
3. Move `mnemocli.exe` to a directory in your PATH
4. Open Command Prompt or PowerShell and run: `mnemocli version`

## Alternative Installation Methods

For automated installation and updates, consider using a package manager:

- **macOS (Homebrew)**: `brew install mnemoshare/tap/mnemocli`
- **Linux (APT/Debian/Ubuntu)**: See [APT repository setup](https://github.com/MnemoShare/apt)
- **Windows (Chocolatey)**: `choco install mnemocli`
- **Docker**: `docker pull mnemoshare/mnemocli`

## Documentation

- [MnemoShare Website](https://mnemoshare.com)
- [CLI Documentation](https://docs.mnemoshare.com/cli)

## License

MnemoShare is proprietary software. See [mnemoshare.com](https://mnemoshare.com) for licensing information.
