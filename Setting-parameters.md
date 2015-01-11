## Synopsis

`effect.<param> = value`

`effect.parameters = {values}`

Sets one ore more effect parameters. Name and type of value depends on the effect.

## Parameters

* string `param`: Name of the parameter
* mixed `value`: Value of the parameters
* table `values`: 

## Returns

* Nothing

## Examples

Setting one parameter at a time
```lua
blur.size = 3
grading.grade = {1.2, 1.1, 0.7}
```

Setting multiple parameters simultaneously
```lua
desaturate.parameters = {stength = 0.6, tint = {255,250,200}}
```