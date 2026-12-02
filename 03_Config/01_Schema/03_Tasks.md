# Tasks Config Schema

Tasks are executable units of management logic that can be added or removed 
through config files. They are organized in the `tasks` wrapper as either 
individual or grouped tasks:

```json
{
    "tasks": {
        "<task-id>": "<individual-task>",
        "<task-group-id>": {
            "<nested-task-id>": "<grouped-task>"
        }
    }
}
```
```php
[
    "tasks" => [
        "<task-id>" => "<individual-task>",
        "<task-group-id>" => [
            "<nested-task-id>" => "<grouped-task>"
        ] 
    ]
]
```

The top-level identifiers (`<task-id>` and `<task-group-id>`) are selectors that 
you pass to Fusion as arguments to trigger management. Identifiers nested within a 
group (`<nested-task-id>`) act as separators, for example, to organize the output 
visually. Both types map to tasks described in following sections.

> If you include the following tasks in your config without any custom settings, 
> you can use shorthand to map task identifiers (`<task-id>` and `<nested-task-id>`) 
> directly to their classes, instead of specifying each task with a full `task` 
> entry.

## Default Image Task

The image `task` collects internal metadata files. These files are located 
inside the current working directory and represent the current state.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Image\\Image"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Image\Image::class
]
```

## Configurable Build Task

The build `task` collects the latest possible versions of external metadata 
files. These files are located outside the current working directory and 
represent the new state.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Build\\Build",
    "source": "<dependency>",
    "environment": {
        "php": {
            "version": "<semver>"
        }
    }
}
```

```php
[
    "task" => \Valvoid\Fusion\Tasks\Build\Build::class,
    "source" => "<dependency>",
    "environment" => [
        "php" => [
            "version" => "<semver>"
        ]
    ]
]
```

### Dependency Source

By default, the build task begins with the collected (imaged) internal root 
metadata. If the optional `source` entry is specified with an inline source 
string, the task will instead build from the provided external metadata 
source.

### PHP Version

By default, the build task validates external metadata against the installed 
PHP version. If the optional `version` entry is set, the task will use that 
value instead.

## Configurable Replicate Task

The replicate `task` collects the snapped versions of external metadata 
files. These files are located outside the current working directory and 
represent the new replicated state.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Replicate\\Replicate",
    "source": "<dependency>",
    "environment": {
        "php": {
            "version": "<semver>"
        }
    }
}
```

```php
[
    "task" => \Valvoid\Fusion\Tasks\Replicate\Replicate::class,
    "source" => "<dependency>",
    "environment" => [
        "php" => [
            "version" => "<semver>"
        ]
    ]
]
```

### Dependency Source

By default, the replicate task begins with the collected (imaged) internal 
root metadata. If the optional `source` entry is specified with an inline 
source string, the task will instead replicate from the provided external 
metadata source.

### PHP Version

By default, the replicate task validates external metadata against the 
installed PHP version. If the optional `version` entry is set, the task 
will use that value instead.

## Configurable Categorize Task

The categorize `task` evaluates the collected metadata to determine which 
external packages must be downloaded and which internal packages can be 
reused.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Categorize\\Categorize",
    "efficiently": "<flag>"
}
```

```php
[
    "task" => \Valvoid\Fusion\Tasks\Categorize\Categorize::class,
    "efficiently" => "<flag>"
]
```

### Efficiently Flag

By default, the categorize task recycles existing packages. If the optional 
`efficiently` entry is set to `false`, the task flags all external metadata 
as downloadable without recycling any existing packages.

## Default Download Task

The download `task` pulls external packages categorized as downloadable 
into the new state directory individually.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Download\\Download"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Download\Download::class
]
```

## Default Copy Task

The copy `task` handles internal packages flagged as reusable and copies 
them into the new state directory individually.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Copy\\Copy"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Copy\Copy::class
]
```

## Default Extend Task

The extend `task` generates `extensions.php` files in the state directory 
of each package.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Extend\\Extend"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Extend\Extend::class
]
```

## Default Inflate Task

The inflate `task` parses loadable code and generates `asap.php` and 
`lazy.php` files in the state directory of each package.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Inflate\\Inflate"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Inflate\Inflate::class
]
```

## Configurable Register Task

The register `task` creates CLI wrappers for executable files, generates the `prefixes.php` file in the stateful directory of each package, as well as the `Autoloader.php` for the root package.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Register\\Register",
    "scope": "system"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Register\Register::class,
    "scope" => "system"
]
```

### Standalone Scope

The optional `scope` parameter determines where standalone CLI wrappers are registered. By default, the task uses the `system` scope and registers wrappers in the following system-wide directories:

- `/usr/local/bin`: Linux/macOS.
- `%ProgramFiles%\Valvoid\bin`: Windows.

If you pass `user` as the scope, wrappers are registered in the following user-wide directories:

- `$HOME/.local/bin`: Linux/macOS.
- `%USERPROFILE%\Valvoid\bin`: Windows.

> If not already included, manually add the corresponding `bin` directory listed above to your `PATH` environment variable to run commands from any directory. Open a new terminal session for the changes to take effect.

## Default Snap Task

The snap `task` generates `snapshot.local.json`, `snapshot.dev.json`, and 
`snapshot.json` in the state directory of the root package.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Snap\\Snap"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Snap\Snap::class
]
```

## Default Stack Task

The stack `task` combines individual packages in the state directory into a 
unified new state.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Stack\\Stack"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Stack\Stack::class
]
```

## Default Shift Task

The shift `task` replaces the current state with the new state.

```json
{
    "task": "Valvoid\\Fusion\\Tasks\\Shift\\Shift"
}
```
```php
[
    "task" => \Valvoid\Fusion\Tasks\Shift\Shift::class
]
```