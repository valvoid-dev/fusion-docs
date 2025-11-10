# Basic Custom Task Example

Tasks are executable units of management logic. They are defined by the 
abstract class `Valvoid\Fusion\Tasks\Task` and can be added or removed 
through config files.

> This example builds on the [Custom Package Manager Example](/06_Extensions/01_Package.md).

The nested Fusion content from the required base example, which we will use 
here, looks like this (other files not shown for simplicity):

- `dependencies`
  - `valvoid/fusion`: Nested Fusion package
    - `src/Tasks/Task.php`: Abstract class file

## Loadable Task Code

To implement a simple hello-world-style executable unit that prints its class 
name, we create the  `Custom.php` file with the following dummy 
[lazy code](/05_Package/01_Schema/05_Code.md#lazy-auto-loadable-code):

```php
namespace Valvoid\Package\Tasks\Custom;

use Valvoid\Fusion\Tasks\Task;

class Custom extends Task
{
    public function execute(): void
    {
        echo self::class . "\n";
    }
}
```

Located at the following path within the project:

- `dependencies`
    - `valvoid/fusion`: Nested Fusion package
        - `src/Tasks/Task.php`: Abstract class file
- `src`: Identifier segments prefix
  - `Tasks/Custom`: Wrapper
    - `Custom.php`: Our custom class

From anywhere inside the project directory, register the lazy code by 
running the lightweight [`register` command](/04_Interaction/01_Terminal/03_Tasks.md#register-command):

```
fusion register
```

## Custom Config Layer

To add the registered code to the common Fusion config, we create the 
`tasks.php` file with the following content:

```php
use Valvoid\Package\Tasks\Custom\Custom;

return [
    "tasks" => [
        "custom" => Custom::class
    ]
];
```

Located at the following path within the project:

- `config`: Directory mapped in extension logic
  - `tasks.php`: Custom config
- `dependencies`
  - `valvoid/fusion`: Nested Fusion package
    - `src/Tasks/Task.php`: Abstract class file
- `src`: Identifier segments prefix
  - `Tasks/Custom`: Wrapper
    - `Custom.php`: Our custom class

The config now defines a task with the `custom` ID, which you can run as a 
command:

```
custom-fusion custom
```