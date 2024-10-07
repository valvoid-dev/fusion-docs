# Docker Installation

## On This Page

- [Image](#image)
- [Tags](#tags)

## Image

Fusion is built on top of PHP's Alpine Linux with all [standalone installation](/02_Installation/01_Standalone.md) 
steps in the global directory `/usr/local/lib/fusion` and pushed to the official [Docker 
Hub repository](https://hub.docker.com/r/valvoid/fusion). To install the `latest` image, use the following command:

```
docker pull valvoid/fusion
```

## Tags

Each release version is tagged as follows:

- If `latest` release.
- major
- major.minor
- major.minor.patch

For example, to install the initial image, use the following command:

```
docker pull valvoid/fusion:1.0.0
```