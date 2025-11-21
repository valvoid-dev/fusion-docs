# Default Config

## Build Task Group

```php
[
    "tasks" => [
        "build" => [
            "image" => Image::class,
            "build" => Build::class,
            "categorize" => Categorize::class,
            "download" => Download::class,
            "copy" => Copy::class,
            "extend" => Extend::class,
            "inflate" => Inflate::class,
            "register" => Register::class,
            "snap" => Snap::class,
            "stack" => Stack::class,
            "shift" => Shift::class
        ]
]
```

## Replicate Task Group

```php
[
    "tasks" => [
        "replicate" => [
            "image" => Image::class,
            "replicate" => Replicate::class,
            "categorize" => Categorize::class,
            "download" => Download::class,
            "copy" => Copy::class,
            "extend" => Extend::class,
            "inflate" => Inflate::class,
            "register" => Register::class,
            "snap" => Snap::class,
            "stack" => Stack::class,
            "shift" => Shift::class
        ]
    ]
]
```

## Register Task Group

```php
[
    "tasks" => [
        "register" => [
            "image" => Image::class,
            "inflate" => Inflate::class,
            "register" => Register::class
        ]
    ]
]
```

## Hub APIs

```php
[
    "hub" => [
        "apis" => [
            "valvoid.com" => Valvoid::class,
            "gitlab.com" => GitLab::class,
            "github.com" => GitHub::class,
            "bitbucket.org" => Bitbucket::class,
            "git" => Git::class,
            "dir" => Dir::class
        ]
    ]
]
```

## Log Serializers

```php
[
    "log" => [
        "serializers" => [
            "stream" => Terminal::class,
            "file" => Text::class
        ]
    ]
]
```