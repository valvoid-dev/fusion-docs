# Docker Installation

Fusion is also available as a [Docker image](https://hub.docker.com/r/valvoid/fusion) containing a pre-installed, system-wide standalone installation based on the official PHP Alpine Linux image.

## Semantic Versioning Tags

- `latest`: Highest semantic version (not necessarily the most recent build).
- major: `1`, `2`, etc. (non-breaking updates).
- major.minor: `1.1`, `2.3`, etc.
- major.minor.patch: `1.1.0`, `2.3.4`, etc.

## Recommended Image

For stability and non-breaking updates in CI/CD pipelines, use the major version tag:

```yaml
image: valvoid/fusion:2
```