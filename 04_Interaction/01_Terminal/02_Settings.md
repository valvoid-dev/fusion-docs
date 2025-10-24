# Terminal Settings Commands

## Config Command

The `config` command lets you interact with the user's `config.json` file, which 
is applied on top of the [persistence layer](/03_Config/01_Schema/01_Layers.md#persisted-files-layer).
Running it without arguments displays all current entries:

```
fusion config 
```

### Add or Update an Entry

Providing a key-value argument adds a new entry or updates an existing one:

```
fusion config hub.apis.valvoid\.com.tokens=AAT-tBrEZ...
```

> Escape dots in nested keys using `\.`.

### Remove an Entry

Providing a key without a value removes the entry:

```
fusion config hub.apis.valvoid\.com.tokens=
```

### Complex Changes

For advanced configuration, it's easier to edit the file directly. For 
details, see the example pages, such as [Tokens](/03_Config/02_Examples/01_Tokens.md) 
and [Custom APIs](/03_Config/02_Examples/02_APIs.md).