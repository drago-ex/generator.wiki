**Generating entities from tables.**

Generation takes place via the console.

**Configuration**

Registers in the configuration file.
```yaml
extensions:
    generator: Drago\Generator\DI\GeneratorExtension
```

Settings for generating entities. All settings can be found in the class: **[Drago\Generator\Options](https://github.com/drago-ex/generator/blob/master/src/Drago/Generator/Options.php#L16)**
```yaml
generator:
    path: %appDir%/Entity
    #suffix: Entity
    extends: Drago\Database\Entity
    #namespace: App\Entity
    property: false
    #propertyVisibility: protected
    constant: false
    #getter: false
    #getterPrimaryNull: false
    #setter: false

    #You will only enable this setting if you have large column names, typical of Oralce.
    #lower: true
```

**Next, you need to set up the console**

- https://github.com/contributte/console

**Commands**

Generate all tables.

```
make:entity
```

Generate a specific table.

```
make:entity table
```

**Prepared package for generator**

Add a dependency on the generator to composer.json and set it according to the documentation.

- https://github.com/drago-ex/generator-cli
