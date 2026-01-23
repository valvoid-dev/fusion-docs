# Standalone MacOS Installation

## Required Environment

Fusion requires at least PHP `8.1.0` to run. Also ensure the required `curl`
and recommended `zip` extensions are available.

> If the `zip` extension is missing, Fusion will use the built-in `Phar`
> extension to process archives, which uses more memory.

## Rootless User-Wide Package

For a user-wide standalone installation from scratch, install a prebuilt
initial package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) into your home directory:

```bash
# download generic package archive
curl -fL "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" \
    -o "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# create dirs if not yet
mkdir -p "$HOME/.local/bin" "$HOME/.valvoid/fusion" &&

# append created bin dir to user profile
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zprofile" &&

# reload profile to add bin dir to PATH variable
source "$HOME/.zprofile" &&

# extract downloaded archive into created dir
tar -zxf "$HOME/Downloads/fusion-1.1.0.tar.gz" \
    -C "$HOME/.valvoid/fusion" &&

# remove extracted archive
rm "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# make CLI file executable
chmod +x "$HOME/.valvoid/fusion/fusion" &&

# create symlink to make Fusion user-wide accessible
ln -s "$HOME/.valvoid/fusion/fusion" "$HOME/.local/bin/fusion" &&

# verify installation
fusion -v
```

The documentation points to a fixed, documented version `1.1.0`. To get the
latest release without breaking changes, for example with patches, or
dependency updates, use the [`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command) and let Fusion build
itself like any other package recursively:

```bash
fusion build dir.path="$HOME/.valvoid/fusion" &&

# make CLI file executable
chmod +x "$HOME/.valvoid/fusion/fusion" &&

# verify installation
fusion -v
```

## System-Wide Root Package

For a system-wide standalone installation from scratch, install a prebuilt
initial package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) into the
optional software directory:

```bash
# download generic package archive
sudo curl -fL "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" \
    -o "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# create dirs if not yet
mkdir -p "/opt/bin" "/opt/valvoid/fusion" &&

# extract downloaded archive into created dir
tar -zxf "$HOME/Downloads/fusion-1.1.0.tar.gz" \
    -C "/opt/valvoid/fusion" &&
    
# remove extracted archive
rm "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# make CLI file executable
chmod +x "/opt/valvoid/fusion/fusion" &&

# create symlink to make Fusion system-wide accessible
ln -s "/opt/valvoid/fusion/fusion" "/opt/bin/fusion"
```

Append the `/opt/bin` directory to the system-wide `PATH` variable:

```bash
sudo nano /etc/paths
```

Reload the updated `PATH` variable:

```bash
sudo exec $SHELL
```

Verify the installation by checking the version as a regular system user
in a new terminal session, without using `sudo`:

```bash
fusion -v
```

The documentation points to a fixed, documented version `1.1.0`. To get the
latest release without breaking changes, for example with patches, or
dependency updates, use the [`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command) and let Fusion build
itself like any other package recursively:

```bash
# let Fusion build itself recursively
sudo fusion build dir.path="/opt/valvoid/fusion" &&

# make CLI file executable
chmod +x "/opt/valvoid/fusion/fusion" &&

# verify installation
fusion -v
```