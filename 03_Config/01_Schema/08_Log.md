# Log Config Schema

Log is the logic object Fusion uses to write runtime events to different channels, 
each represented by a serializer in the `serializers` wrapper:

```json
{
    "log": {
        "serializers": {
            "<serializer-id>": "<serializer>"
        }
    }
}
```
```php
[
    "log" => [
        "serializers" => [
            "<serializer-id>" => "<serializer>"
        ] 
    ]
]
```

The identifiers (`<serializer-id>`) are simple keys without any additional 
functionality and map to serializers described in the following sections.

> If you include the following serializers in your configuration without custom 
> settings, you can use shorthand to map serializer identifiers (`<serializer-id>`) 
> directly to their classes, instead of specifying each serializer with a full 
> `serializer` entry.

## Configurable Stream Serializers

The stream `serializer` formats log events and writes them to the standard 
output stream. Fusion provides two prebuilt stream serializer implementations. 
One for highlighted terminal output:

```json
{
    "serializer": "Valvoid\\Fusion\\Log\\Serializers\\Streams\\Terminal\\Terminal",
    "threshold": "<level>"
}
```
```php
[
    "serializer" => \Valvoid\Fusion\Log\Serializers\Streams\Terminal\Terminal::class,
    "threshold" => "<level>"
]
```

And one for parseable JSON output:

- `Valvoid\\Fusion\\Log\\Serializers\\Streams\\JSON\\JSON`: JSON
- `\Valvoid\Fusion\Log\Serializers\Streams\JSON\JSON::class`: PHP

### Threshold Level

By default, the threshold level is `info`. If the optional `threshold` entry is 
set, the serializer will use that value. Regardless of the value, each event is 
evaluated against all levels in a fixed top-down sequence:

- `debug`, `\Valvoid\Fusion\Log\Events\Level::DEBUG`
- `verbose`, `\Valvoid\Fusion\Log\Events\Level::VERBOSE`
- `info`, `\Valvoid\Fusion\Log\Events\Level::INFO`: default
- `notice`, `\Valvoid\Fusion\Log\Events\Level::NOTICE`
- `warning`, `\Valvoid\Fusion\Log\Events\Level::WARNING`
- `error`, `\Valvoid\Fusion\Log\Events\Level::ERROR`

For example, with the default threshold `info`, events at `info`, `notice`, 
`warning`, and `error` will be logged.

## Configurable File Serializers

The file `serializer` formats log events and writes them to a file in the user's 
state directory. Fusion provides two prebuilt file serializer implementations. 
One for plain text output:

```json
{
    "serializer": "Valvoid\\Fusion\\Log\\Serializers\\Files\\Text\\Text",
    "filename": "<format>",
    "threshold": "<level>"
}
```
```php
[
    "serializer" => \Valvoid\Fusion\Log\Serializers\Files\Text\Text::class,
    "filename" => "<format>",
    "threshold" => "<level>"
]
```

And one for parseable JSON output:

- `Valvoid\\Fusion\\Log\\Serializers\\Files\\JSON\\JSON`: JSON
- `\Valvoid\Fusion\Log\Serializers\Files\JSON\JSON::class`: PHP

### Threshold Level

By default, the threshold level is `warning`. If the optional `threshold` entry is
set, the serializer will use that value. Regardless of the value, each event is
evaluated against all levels in a fixed top-down sequence:

- `debug`, `\Valvoid\Fusion\Log\Events\Level::DEBUG`
- `verbose`, `\Valvoid\Fusion\Log\Events\Level::VERBOSE`
- `info`, `\Valvoid\Fusion\Log\Events\Level::INFO`
- `notice`, `\Valvoid\Fusion\Log\Events\Level::NOTICE`
- `warning`, `\Valvoid\Fusion\Log\Events\Level::WARNING`: default
- `error`, `\Valvoid\Fusion\Log\Events\Level::ERROR`

For example, with the default value set to `warning`, events at the 
`warning` and `error` levels will be logged.

### Filename Format

By default, the filename format is `Y.m.d`. If the optional `filename` entry is
set to one of the following, the serializer will use that value:

- `Y.m`: 2024.12
- `Y.m.d`: 2024.12.06
- `Y.m.d_H:i`: 2024.12.01_20:01
- `Y.m.d_H`: 2024.04.09_07
- `Y`: 2024

The format constants follow PHP's standard `date` function. `Y` for a four-digit 
year, `m` for a two-digit month, `d` for a two-digit day, `H` for a two-digit 
hour (24-hour format), and `i` for a two-digit minute. For more details, see 
the official PHP documentation.