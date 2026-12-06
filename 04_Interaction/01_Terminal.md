# Terminal Interaction

To maintain your packages, Fusion provides task and config commands with optional runtime arguments that temporarily overlay or persistently update the lower [config layers](/03_Config/01_Schema/01_Layers.md):

```
fusion <command> [args]
```

## Build Command

The `build` command triggers the [build task group](/03_Config/02_Default.md#build-task-group)
that updates/upgrades all packages to the latest possible version or
regenerates the existing [state](/05_Package/01_Schema/03_Structure.md#stateful-path-indicator) and
[mutable](/05_Package/01_Schema/03_Structure.md#mutable-path-indicator) directories if there is no new version of a package.

In your terminal, set the working directory to any directory within the package
you want Fusion to manage and execute the command:

```
fusion build
```

In addition, you can append the following [runtime layer](/03_Config/01_Schema/01_Layers.md#runtime-arguments-layer)
extensions to the command and configure the group depending on your use case:

### Source Config

Pass an inline source to build from an external metadata source, such as:

```
fusion build build.source=valvoid.com/valvoid/fusion/2.4.0
```

### Environment Config

Mock a custom environment by specifying a semantic core version, such as:

```
fusion build build.environment.php.version=8.3.0
```

### Efficiency Config

Disable the efficiency behavior of the `categorize` helper task to rebuild
internal packages:

```
fusion build categorize.efficiently=false
```

### Scope Config

By default, standalone CLI wrappers are registered system-wide. To register them user-wide instead, pass `user` as the scope:

```bash
fusion build register.scope=user
```

## Register Command

The `register` command triggers the [register task group](/03_Config/02_Default.md#register-task-group) that creates CLI wrappers for executable files, generates the `prefixes.php` file in the stateful directory of each package, and generates the `Autoloader.php` for the root package.

In your terminal, set the working directory to any directory within the package you want Fusion to manage and execute the command:

```bash
fusion register
```

In addition, you can append the following [runtime layer](/03_Config/01_Schema/01_Layers.md#runtime-arguments-layer) extensions to the command and configure the group depending on your use case:

### Scope Config

By default, standalone CLI wrappers are registered system-wide. To register them user-wide instead, pass `user` as the scope:

```bash
fusion register register.scope=user
```

## Replicate Command

The `replicate` command triggers the [replicate task group](/03_Config/02_Default.md#replicate-task-group) that clones all
snapped (once built) nested (dependency) packages.

In your terminal, set the working directory to any directory within the package
you want Fusion to manage and execute the command:

```
fusion replicate
```

In addition, you can append the [runtime layer](/03_Config/01_Schema/01_Layers.md#runtime-arguments-layer)
extensions to the command and configure the group depending on your use case:

### Source Config

Pass an inline source to replicate from an external metadata source, such as:

```
fusion replicate replicate.source=valvoid.com/valvoid/fusion/2.4.0
```

If no source is provided, the main task replicates from the cached snapshot files
of the internal root package. These snapshot files can be manually manipulated.

### Environment Config

Mock a custom environment by specifying a semantic core version, such as:

```
fusion replicate replicate.environment.php.version=8.3.0
```

### Efficiency Config

Disable the efficiency behavior of the `categorize` helper task to
rebuild internal packages:

```
fusion replicate categorize.efficiently=false
```

### Scope Config

By default, standalone CLI wrappers are registered system-wide. To register them user-wide instead, pass `user` as the scope:

```bash
fusion replicate register.scope=user
```

## Dir Config Arguments

By default, the [primitive `path`](/03_Config/01_Schema/02_Primitive.md#dir) entry specifies the root directory of a
package, which is extracted from the current working directory.

To configure a specific directory, use the following command:

```
fusion build dir.path=directory
```

To make the current working directory `clearable`, allowing it to replace unknown
content (content not associated with a package), pass the flag as follows:

```
fusion replicate \
    replicate.source=valvoid.com/valvoid/fusion/2.4.0 \
    dir.clearable=true
```

## Hub Config Arguments

To configure [hub APIs](/03_Config/01_Schema/07_Hub.md) with a temporary token for
use within the `build` and `replicate` task groups, you can set a token as shown in
the following GitLab example:

```
fusion build "hub.apis.gitlab\.com.tokens=glpat-cR8Q-g..."
```

Note that the config contains an escaped character `gitlab\.com`. This is necessary
because the runtime layer config parser splits developer input (array keys) based
on dots.

## Log Config Arguments

To adjust the level of detail in the output, you can configure the [log](/03_Config/01_Schema/08_Log.md)
threshold. For example, setting the log level of the `stream` serializer to
`debug` will provide maximum output within the `build` task group:

```
fusion build log.serializers.stream.threshold=debug
```

Possible values for `stream` and `file` serializers are:

- Maximal `debug` output.
- `verbose`
- Default `info` stream level.
- `notice`
- Default `warning` file level.
- Minimal `error` output.

## Config Command

The `config` command lets you interact with the user's `config.json` file, which
is applied on top of the [persistence layer](/03_Config/01_Schema/01_Layers.md#persisted-files-layer).
Running it without arguments displays all current entries:

```
fusion config
```

Providing a key-value argument adds a new entry or updates an existing one:

```
fusion config hub.apis.valvoid\.com.tokens=AAT-tBrEZ...
```

> Escape dots in keys using `\.`.

Providing a key without a value removes the entry:

```
fusion config hub.apis.valvoid\.com.tokens=
```

> For advanced configuration, it's easier to edit the file directly. For details, see the example pages, such as [Tokens](/03_Config/03_Examples/01_Tokens.md) and [Custom APIs](/03_Config/03_Examples/02_APIs.md).

## General Options

In addition to task and config commands, Fusion provides general options that apply to the installed package manager:

```
fusion <option>
```

They are not chainable and must be passed individually in either short or long form:

- `-v`|`--version`: Installed version.
- `-p`|`--paths`: Root, config, state, and cache directories.
- `-h`|`--help`: Help information.