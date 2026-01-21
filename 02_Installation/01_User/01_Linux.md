# User-Wide Linux Installation

## Required Environment

Fusion requires at least PHP `8.1.0` to run. Also ensure the required `curl` 
and recommended `zip` extensions are available.

> If the `zip` extension is missing, Fusion will use the built-in `Phar` 
> extension to process archives, which uses more memory.

## Prebuilt Generic Package

For a user-wide standalone installation from scratch, we use a prebuilt 
executable package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc). 

```bash
# download the archive
curl -fL "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" \
    -o "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# create bin dir if not yet
mkdir -p "$HOME/.local/bin" "$HOME/.valvoid/fusion" &&

# reload current user profile to add the binary dir to the
source "$HOME/.profile" &&

# extract the downloaded archive into the installation directory
tar -zxf "$HOME/Downloads/fusion-1.1.0.tar.gz" \
    -C "$HOME/.valvoid/fusion" &&
    
# remove the extracted archive
rm "$HOME/Downloads/fusion-1.1.0.tar.gz" &&

# make the CLI file executable
chmod +x "$HOME/.valvoid/fusion/fusion" &&

# create a symbolic link to make Fusion user-wide available
ln -s "$HOME/.valvoid/fusion/fusion" "$HOME/.local/bin/fusion" &&

# verify the installation
fusion -v
```

> The documentation points to a fixed, documented version `1.1.0`. To get the 
> latest release, for example with patches, use the update steps below.

## Recursive Update

To update Fusion without breaking changes, run the [`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command):

```bash
fusion build dir.path="$HOME/.valvoid/fusion" &&

# make the CLI file executable
chmod +x "$HOME/.valvoid/fusion/fusion" &&

# verify the installation
fusion -v
```

> For upgrade, see the Upgrade page in the documentation if any.