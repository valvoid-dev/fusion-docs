# Distribution Schema

The Fusion package manager config is distributed across layers in a top-down 
hierarchy. Higher layers overlay and modify lower ones where their content 
intersects.

## On This Page

- [Runtime Layer](#runtime-layer)
- [Persistence Layer](#persistence-layer)
- [Default Layer](#default-layer)

## Runtime Layer

The custom runtime layer is the highest layer, created from the passed arguments. 
It overlays the persistence and default layers. For detailed examples, see 
the [terminal](/04_Interaction/01_Terminal.md) and 
[docker](/04_Interaction/02_Docker.md) interactions.

## Persistence Layer

The custom persistence layer is the middle layer, built from the files in the 
[`/extensions/config` directory](/05_Package/01_Schema/03_Structure.md#extensions), 
which then overlays the default layer. 

### Extension Group

Since Fusion supports an infinite number of [stackable extensions](/05_Package/01_Schema/03_Structure.md#extensions),
each extender must group the custom configuration within its own nested
[package identifier](/05_Package/01_Schema/02_Primitive.md#id) directory.
The subdirectory must correspond to
an existing package. Otherwise, it will be deleted (maintained) by the
[`extend` task](/03_Config/01_Schema/03_Build.md#extend) during the next run.

For detailed examples, see the persistence page [hub](/03_Config/02_Persistence/01_Hub.md)
and the "Extensions" chapter.

## Default Layer

The default layer is built from the files in the `/config` directory and includes 
pre-configured settings. These default values are detailed on the following pages 
in this chapter:

- [Build](/03_Config/01_Schema/03_Build.md)
- [Inflate](/03_Config/01_Schema/04_Inflate.md)
- [Register](/03_Config/01_Schema/05_Register.md)
- [Replicate](/03_Config/01_Schema/06_Replicate.md)
- [Hub](/03_Config/01_Schema/07_Hub.md)
- [Log](/03_Config/01_Schema/08_Log.md)