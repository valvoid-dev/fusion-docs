# Minor Release Changes

## Executable Path Indicator

Version 2.3.0 introduces the 
[`executable` metadata entry](/05_Package/01_Schema/03_Structure.md#executable-path-indicator). It allows packages to expose their CLI entry point files or collect dependency executables in a directory:

```json
{
    "structure": {
        "/path": "executable"
    }
}
```