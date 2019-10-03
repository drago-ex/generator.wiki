**Configuration**

Registers in the configuration file.
```yaml
extensions:
    console: Contributte\Console\DI\ConsoleExtension(%consoleMode%)
    generator: Drago\Generator\DI\GeneratorExtension(@dibi.connection)
```

Settings for generating entities. All settings can be found in the class: **[Drago\Generator\Options](https://github.com/drago-ex/generator/blob/master/src/Generator/Generator/Options.php)**
```yaml
console:
    name: Symfony Console
    catchExceptions: false
    autoExit: false
    lazy: false

generator:
    path: %appDir%/Model/Entity
    namespace: App\Model\Entity
```

**CLI**
```php
#!/usr/bin/env php
<?php

declare(strict_types = 1);

require __DIR__ . '/vendor/autoload.php';

exit(App\Bootstrap::boot()
    ->createContainer()
    ->getByType(Contributte\Console\Application::class)
    ->run());
```

**Commands**

Generate all tables.

```
generate:entity
```

Generate a specific table.

```
generate:entity table
```
