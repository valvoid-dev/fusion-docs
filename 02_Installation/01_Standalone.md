# Standalone Installation

## Required Environment

Fusion requires at least PHP `8.1.0` to run. Check the installed version on 
your system:

```
php -v
```

Ensure the required `curl` and recommended `zip` extensions are available:

```
php -m
```

> If the `zip` extension is missing, Fusion will use the built-in `Phar` 
> extension to process archives, which uses more memory.

## Prebuilt Generic Package

For a system-wide standalone installation from scratch, we use a prebuilt 
executable package from the [generic package registry](https://gitlab.com/valvoid/fusion/code/-/packages?orderBy=version&sort=desc).

### Linux Commands

Download the compressed `standalone-build.tar.gz` archive for version `1.1.0`:

```
curl -fL "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" \
    -o "$HOME/Downloads/fusion-1.1.0.tar.gz"
```

Create the system-wide installation directory:

```
sudo mkdir -p /opt/valvoid/fusion
```

Extract the downloaded archive into the installation directory:

```
sudo tar -zxf "$HOME/Downloads/fusion-1.1.0.tar.gz" \
    -C /opt/valvoid/fusion
```

Create a symbolic link to make Fusion globally available:

```
sudo ln -s /opt/valvoid/fusion/fusion /usr/local/bin/fusion
```

Verify the installation by checking the version:

```
fusion -v
```

The output should be:

```
 ___ _   _ ___ ___ ___  _  _
| __| | | / __|_ _/ _ \| \| |
| _|| |_| \__ \| | (_) | .` |
|_|  \___/|___/___\___/|_|\_|

Fusion - PHP Package Manager
version 1.1.0
```

### macOS Commands

Download the compressed `standalone-build.tar.gz` archive for version `1.1.0`:

```
curl -fL "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" \
    -o "$HOME/Downloads/fusion-1.1.0.tar.gz"
```

Create the system-wide installation directory:

```
sudo mkdir -p /opt/valvoid/fusion
```

Extract the downloaded archive into the installation directory:

```
sudo tar -zxf "$HOME/Downloads/fusion-1.1.0.tar.gz" \
    -C /opt/valvoid/fusion
```

Ensure the required symbolic link directory exists:

```
sudo mkdir -p /usr/local/bin
```

Create a symbolic link to make Fusion globally available:

```
sudo ln -s /opt/valvoid/fusion/fusion /usr/local/bin/fusion
```

Verify the installation by checking the version:

```
fusion -v
```

The output should be:

```
 ___ _   _ ___ ___ ___  _  _
| __| | | / __|_ _/ _ \| \| |
| _|| |_| \__ \| | (_) | .` |
|_|  \___/|___/___\___/|_|\_|

Fusion - PHP Package Manager
version 1.1.0
```

### Windows Commands

Start PowerShell as Administrator and download the compressed 
`standalone-build.tar.gz` archive for version `1.1.0`:

```
Invoke-WebRequest -Uri "https://gitlab.com/api/v4/projects/62331610/packages/generic/fusion/1.1.0/standalone-build.tar.gz" `
    -OutFile "$env:USERPROFILE\Downloads\fusion-1.1.0.tar.gz"
```

Create the system-wide installation directories:

```
New-Item -ItemType Directory -Force `
    -Path "C:\Program Files\Valvoid\Fusion","C:\Program Files\Valvoid\bin"
```

Extract the archive into the installation directory:

```
tar -xzf "$env:USERPROFILE\Downloads\fusion-1.1.0.tar.gz" `
    -C "C:\Program Files\Valvoid\Fusion"
```

Create a launcher batch file:

```
Set-Content -Encoding UTF8 "C:\Program Files\Valvoid\bin\fusion.bat" `
    -Value '@echo off`nphp "C:\Program Files\Valvoid\Fusion\fusion" %*'
```

Add the bin folder to the system `PATH` for all users:

```
setx /M PATH "C:\Program Files\Valvoid\bin;%PATH%"
```

> Restart PowerShell for the updated `PATH` to take effect.

Verify the installation by checking the version:

```
fusion -v
```

The output should be:

```
 ___ _   _ ___ ___ ___  _  _
| __| | | / __|_ _/ _ \| \| |
| _|| |_| \__ \| | (_) | .` |
|_|  \___/|___/___\___/|_|\_|

Fusion - PHP Package Manager
version 1.1.0
```

## Recursive Update

To update Fusion without breaking changes, run the [`build` command](/04_Interaction/01_Terminal/03_Tasks.md).
For major migrations, see the Migration page in the documentation.

### Linux / macOS Command

Open the terminal in the installation directory and run:

```
sudo fusion build
```

### Windows Command

Open PowerShell as Administrator in the installation directory and run:

```
fusion build
```