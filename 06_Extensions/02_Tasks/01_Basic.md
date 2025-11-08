# Basic Custom Task Example

Tasks are executable units of workload logic. They are defined by the 
abstract class `Valvoid\Fusion\Tasks\Task` and can be added or removed 
through config files.

> This example builds on the [Custom Package Manager Example](/06_Extensions/01_Package.md).

The project structure from the required base example, which we will use here, 
looks like this (other files not shown for simplicity):

- `config`: Empty, readable, mapped dir
- `dependencies`: Nested Fusion package
  - `valvoid`
    - `fusion`
      - `src`: Code organization we mirror
        - `Tasks`
          - `Task.php`: Abstract class file
- `src`: Mirrored code organization
  - `Tasks`: Custom tasks

## Loadable Task Code

To implement a hello-world-style executable unit that simply prints its
class name, create the `Custom` directory inside the `Tasks` directory and
add the `Custom.php` file with the following dummy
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

The source directory now contains the unregistered lazy code:

- `src`: Mirrored code organization
  - `Tasks`: Custom tasks
    - `Custom`
      - `Custom.php`

From anywhere inside the project directory, register the created lazy code by
running the lightweight [`register` command](/04_Interaction/01_Terminal/03_Tasks.md#register-command):

```
fusion register
```

## Custom Config Layer

To add the registered code to the common Fusion config, we create the 
`tasks.php` file inside the `config` directory with the following content:

```php
use Valvoid\Package\Tasks\Custom\Custom;

return [
    "tasks" => [
        "custom" => Custom::class
    ]
];
```

The simplified project directory now looks like this:

- `config`: Dir mapped in extension logic
  - `tasks.php`: Custom config 

The config now defines a task with the `custom` ID, which you can run as a 
command:

```
custom-fusion custom
```

