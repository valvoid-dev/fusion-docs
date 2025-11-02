# Config Layers

The Fusion package manager configuration is distributed across three layers in a 
top-down hierarchy. Higher layers overlay and modify lower ones where their 
content intersects.

## Runtime Arguments Layer

The runtime layer is the highest layer, created from the arguments passed at 
runtime. It overlays the persistence and default layers. For examples, see 
the [terminal](/04_Interaction/01_Terminal/03_Tasks.md) and 
[docker](/04_Interaction/02_Docker.md) interactions.

## Persisted Files Layer

The persistence layer includes default configuration files provided by extender 
packages, with the user's own `config.json` in the system configuration 
directory applied on top.

## Default Files Layer

The default layer is built from the files in the `/config` directory and includes 
pre-configured settings. These default values are detailed on the following pages 
in this chapter:

- [Build](/03_Config/01_Schema/03_Build.md)
- [Inflate](/03_Config/01_Schema/04_Inflate.md)
- [Register](/03_Config/01_Schema/05_Register.md)
- [Replicate](/03_Config/01_Schema/06_Replicate.md)
- [Hub](/03_Config/01_Schema/07_Hub.md)
- [Log](/03_Config/01_Schema/08_Log.md)