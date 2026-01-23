# User-Wide MacOS Installation

## Required Environment

Fusion requires at least PHP `8.1.0` to run. Also ensure the required `curl`
and recommended `zip` extensions are available.

> If the `zip` extension is missing, Fusion will use the built-in `Phar`
> extension to process archives, which uses more memory.

## Prebuilt Generic Package

For a user-wide standalone installation from scratch, use a prebuilt
executable package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) and install it
as a single chained command using the logical AND operator `&&`:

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

> The documentation points to a fixed, documented version `1.1.0`. To get the
> latest release, for example with patches, use the update steps below.

## Recursive Update

Since Fusion is also a package that depends on itself in its metadata, you can
rebuild it without introducing breaking changes by running the
[`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command) command as a single chained command using the logical AND
operator `&&`:

```bash
fusion build dir.path="$HOME/.valvoid/fusion" &&

# make CLI file executable
chmod +x "$HOME/.valvoid/fusion/fusion" &&

# verify installation
fusion -v
```