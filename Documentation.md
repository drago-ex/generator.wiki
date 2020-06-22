**Drago Generator**

You can generate entities or form data classes.

**Extension registration**
```neon
extensions:
	generator: Drago\Generator\DI\GeneratorExtension
```

**Generator settings**
```neon
generator:
	# base
	constant: true
	lower: false # You will only enable this setting if you have large column names, typical of Oralce.

	# generator entity
	path: %appDir%/entity
	suffix: Entity
	extends: Drago\Database\Entity
	namespace: App\Entity
	attributeColumn: true

	# generator form data
	pathFormData: %appDir%/data
	suffixFormData: Data
	extendsFormData: Drago\Utils\ExtraArrayHash
	namespaceFormData: App\Data
```

Console package configuration is required:
- https://github.com/contributte/console

**Console commands**

- All Entity **```make:entity```** or specific table **```make:entity table```**
- All Form data **```make:formData```** or specific table **```make:formData table```**

**Prepared package for generator**
- https://github.com/drago-ex/generator-cli
