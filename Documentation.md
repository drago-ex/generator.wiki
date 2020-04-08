**Configuration**

Registers in the configuration file.
```yaml
extensions:
    generator: Drago\Generator\DI\GeneratorExtension
```

Settings for generating entities. All settings can be found in the class: **[Drago\Generator\Options](https://github.com/drago-ex/generator/blob/master/src/Drago/Generator/Generator/Options.php)**
```yaml
generator:
    path: %appDir%/Entity
    namespace: App\Entity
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

**Prepared package for generating entities**

It also supports multiple generation of entities from different databases.

- https://github.com/drago-ex/generator-cli

**Documentation**
- https://github.com/contributte/console
