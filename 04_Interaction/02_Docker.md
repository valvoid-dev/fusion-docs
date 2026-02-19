# Docker Interaction

> This page extends [Docker installation](/02_Installation/03_Docker.md#recommended-images) 
> with a renamed `fusion` image tag for local development machines. For 
> pipelines, see the terminal interaction. Pipelines require no extra steps 
> because you are already running inside a container.

## User Inside Container

On macOS and Windows, the container runs inside a VM with a mapped `root` 
user, so mounting the current directory as the `package` volume is enough:

```bash
docker run \
    --volume .:/package \
    fusion [command]
```

On Linux, you must pass the user to ensure correct file permissions.
Since the container has no such user, also mount the files for username 
and the home directory:

```bash
docker run \
    --user $(id -u):$(id -g) \
    --volume .:/package \
    --volume /etc/passwd:/etc/passwd:ro \
    --volume /etc/group:/etc/group:ro \
    --volume $HOME:$HOME \
    fusion [command]
```

## Custom Config File

On macOS and Windows, the home directory is inside the container. To make 
Fusion use a custom `config.json` file, mount it explicitly:

```bash
docker run \
    --volume .:/package \
    --volume <dir>/config.json:$HOME/.config/valvoid/fusion/config.json \
    fusion [command]
```

On Linux, the home directory is already mounted, so you can simply create 
the `$HOME/.config/valvoid/fusion/config.json` file.