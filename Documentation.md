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
    #suffix: Entity
    extends: Drago\Database\Entity
    namespace: Drago\Authorization\Entity
    #property: true
    #propertyVisibility: protected
    #constant: true
    #getter: false
    #getterPrimaryNull: false
    #setter: true
    #lower: lower
```

**Next, you need to set up the console**

- https://github.com/contributte/console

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

Supports multiple generation of entities from different databases.

- https://github.com/drago-ex/generator-cli
