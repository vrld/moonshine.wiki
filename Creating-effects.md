## Synopsis

`effect = shine.<name>(params)`

Loads and initializes effect `name`.

## Parameters

* string `name`: Name of the effect
* table `params`: Initial parameters for the effect (optional)

## Returns

* Effekt `effect`

## Examples

```lua
blur = shine.boxblur()
```

```lua
grading = shine.colorgradesimple{grade = {1.2, 1.1, 0.7}}
```