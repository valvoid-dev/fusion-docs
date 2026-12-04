# Minor Release Changes

## Updating Existing Packages

To apply the latest non-breaking changes to an existing package, run the
[`build` command](/04_Interaction/01_Terminal/03_Tasks.md#build-command)  from the package's root directory:

```bash
fusion build
```

For user-wide packages, explicitly pass the user-wide registration `scope`:

```bash
fusion build register.scope=user
```

## Executable Path Indicator

Version 2.4.0 exposes its CLI entry point through the `executable` path indicator:

```json
{
    "structure": {
        "/fusion": "executable"
    }
}
```

For standalone system-wide and user-wide installations, the existing commands remain unchanged:

```bash
fusion <command>
```

When building your own package manager on top of Fusion, Fusion generates a dependency wrapper that can be executed directly from the project root without manually creating one:

```bash
./fusion <command>
```