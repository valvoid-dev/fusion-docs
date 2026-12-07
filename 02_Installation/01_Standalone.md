# Standalone Installation

## Required Environment

Fusion requires at least PHP `8.2.0` to run. Also ensure the required `curl` 
and recommended `zip` extensions are available.

> If the `zip` extension is missing, Fusion will use the built-in `Phar` 
> extension to process archives, which uses more memory.

## Installer Script File

For a user-friendly installation from scratch, download the 
[installer script](https://gitlab.com/valvoid/fusion/installer), which performs all required installation steps for you. 

```bash
php -r "copy('https://valvoid.com/fusion-installer', 'fusion-installer.php');"
```

The installer downloads a pre-built package from the [generic GitLab registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) and extracts it into the conventional directories depending on your operating system:

- `/opt/valvoid/fusion`: Linux/macOS system-wide.
- `$HOME/.valvoid/fusion`: Linux/macOS user-wide.
- `%ProgramFiles%\Valvoid\Fusion`: Windows system-wide.
- `%USERPROFILE%\Valvoid\Fusion`: Windows user-wide.

It also creates a CLI executable named `fusion` for terminal use in the following directories:

- `/usr/local/bin`: Linux/macOS system-wide.
- `$HOME/.local/bin`: Linux/macOS user-wide.
- `%ProgramFiles%\Valvoid\bin`: Windows system-wide.
- `%USERPROFILE%\Valvoid\bin`: Windows user-wide.

> If not already included, manually add the corresponding `bin` directory listed above to your `PATH` environment variable to run Fusion commands from any directory. Open a new terminal session for the changes to take effect.

Run the downloaded installer script. It will display the installation steps for your operating system and ask for confirmation before proceeding:

> System-wide installation requires elevated privileges. Run the installer with `sudo` on Linux or macOS, or run PowerShell as Administrator on Windows.

```bash
php fusion-installer.php --version="2.4.0"
```

Available options:

- `--version=`: Pass a specific version from the 
[generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) (required).
- `--scope=`: Defaults to `user` for user-wide installation. Pass
  `system` to install Fusion system-wide.

Verify the installation by checking the version:

```bash
fusion -v
```

Or display the installation paths:

```bash
fusion -p
```

## Non-Breaking Changes

The documentation uses a fixed version `2.4.0`. To get the latest release
without breaking changes, such as patches or dependency updates, use the
[`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command)  from the installed directory and let Fusion build 
itself just like any other package:

```bash
fusion build
```

For user-wide installations, pass the corresponding registration `scope`:

```bash
fusion build register.scope=user
```