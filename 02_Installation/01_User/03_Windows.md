# User-Wide Windows Installation

## Required Environment

Fusion requires at least PHP `8.1.0` to run. Also ensure the required `curl`
and recommended `zip` extensions are available.

> If the `zip` extension is missing, Fusion will use the built-in `Phar`
> extension to process archives, which uses more memory.

## Prebuilt Generic Package

For a user-wide standalone installation from scratch, use a prebuilt
executable package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc) and install it
as a single chained command using the `;`:

```powershell
# download generic package archive
Invoke-WebRequest -Uri "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" `
    -OutFile "$env:USERPROFILE\Downloads\fusion-1.1.0.tar.gz";

# create dirs
New-Item -ItemType Directory -Force `
    -Path "$env:USERPROFILE\Valvoid\Fusion","$env:USERPROFILE\Valvoid\bin";

# extract downloaded archive into created dir
tar -xzf "$env:USERPROFILE\Downloads\fusion-1.1.0.tar.gz" `
    -C "$env:USERPROFILE\Valvoid\Fusion";

# remove extracted archive
Remove-Item "$env:USERPROFILE\Downloads\fusion-1.1.0.tar.gz";

# create launcher batch file
Set-Content "$env:USERPROFILE\Valvoid\bin\fusion.bat" `
    -Value '@php "$env:USERPROFILE\Valvoid\Fusion\fusion" %*';

# extend PATH variable
setx PATH "$env:USERPROFILE\Valvoid\bin;$env:PATH";
```

Restart PowerShell to update `PATH` variable and verify installation:

```powershell
fusion -v
```

> The documentation points to a fixed, documented version. To get the 
> latest release, for example with patches, use the update steps below.

## Recursive Update

Since Fusion is also a package that depends on itself in its metadata, you can
rebuild it without introducing breaking changes by running the
[`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command):

```
fusion build "dir.path=$env:USERPROFILE\Valvoid\Fusion"
```