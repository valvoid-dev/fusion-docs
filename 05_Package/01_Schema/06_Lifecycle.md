# Lifecycle Schema

Internally, the metadata representing and describing the package consists of a
monolithic data structure with sequential and associative entries. This page 
explains the schema of the optional `lifecycle` part of these entries.

## On This Page

- [Copy](#copy)
- [Download](#download)
- [Install](#install)
- [Update](#update)
- [Migrate](#migrate)
- [Delete](#delete)

## Copy

The optional `copy` entry contains a PHP file relative to own package root, 
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["copy"] = "/lifecycle/copy.php";
```

The content of the file is a custom on-copy callback script that is executed by 
the [stack task](/03_Config/01_Schema/03_Build.md#stack) after the entire new 
state has been stacked in the [cache directory](/05_Package/01_Schema/03_Structure.md#cache) 
and the associated package has been recycled by copying it from the currently 
existing internal state.

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if 
something is done or `false` if nothing is done, such as:

```php
return true;
```

## Download

The optional `download` entry contains a PHP file relative to own package root,
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["download"] = "/lifecycle/download.php";
```

The content of the file is a custom on-download callback script that is executed by
the [stack task](/03_Config/01_Schema/03_Build.md#stack) after the entire new
state has been stacked in the [cache directory](/05_Package/01_Schema/03_Structure.md#cache)
and the associated package has been downloaded from a remote source.

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if
something is done or `false` if nothing is done, such as:

```php
return true;
```

## Install

The optional `install` entry contains a PHP file relative to own package root,
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["install"] = "/lifecycle/install.php";
```

The content of the file is a custom on-install callback script that is executed by
the [shift task](/03_Config/01_Schema/03_Build.md#shift) after the entire new 
state has been moved from the cache directory to the current working directory 
and the associated package has been downloaded from a remote source.

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if
something is done or `false` if nothing is done, such as:

```php
return true;
```

## Update

The optional `update` entry contains a PHP file relative to own package root,
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["update"] = "/lifecycle/update.php";
```

The content of the file is a custom on-update callback script that is executed by
the [shift task](/03_Config/01_Schema/03_Build.md#shift) after the entire new
state has been moved from the cache directory to the current working directory
and the associated package has been recycled by copying it from the previous 
existing internal state.

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if
something is done or `false` if nothing is done, such as:

```php
return true;
```

## Migrate

The optional `migrate` entry contains a PHP file relative to own package root,
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["migrate"] = "/lifecycle/migrate.php";
```

The content of the file is a custom on-migrate callback script that is executed by
the [copy task](/03_Config/01_Schema/03_Build.md#copy) during the internal package 
recycling process and there are two versions of the package. The current internal 
and the downloaded external inside the cache directory.

The script of the higher package version may migrate the content from or to the 
lower version using the following passed variables:

```php
// lower version package variables
// absolute cache or working directory and
// inline version 
$dir;
$version;
```

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if
something is done or `false` if nothing is done, such as:

```php
// nothing done
// use the default migration for this version
return false;
```

By default, if no custom callback script is available or if it returns the `false` 
indicator, the copy task tries to migrate the extension content itself if one 
of the following conditions is met:
 
- The [semantic version](/05_Package/01_Schema/02_Primitive.md#version) has no major breaking changes.
- The [extensions](/05_Package/01_Schema/03_Structure.md#extensions) structure is the same.

## Delete

The optional `delete` entry contains a PHP file relative to own package root,
starting with a leading forward slash, such as:

```php
$metadata["lifecycle"]["delete"] = "/lifecycle/delete.php";
```

The content of the file is a custom on-delete callback script that is executed by
the [shift task](/03_Config/01_Schema/03_Build.md#shift) during cleanup before 
the entire new state is moved from the cache directory to the current working 
directory and the associated package is obsolete.

The script may have [debug serializer](/04_Interaction/01_Terminal.md#log-config) output, such as:

```php
echo "debug log message";
```

The script may trigger a default PHP error, warning, or notice, such as:

```php
trigger_error("message", E_USER_ERROR);
```

After successful execution, the script returns the boolean indicator `true` if
something is done or `false` if nothing is done, such as:

```php
return true;
```