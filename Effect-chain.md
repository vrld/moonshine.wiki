## Synopsis

`Effect:chain(other)`

Chains two effects. `other` will be applied after the first effect.

## Parameters

* [Effect][Effect-type] `other`: Effect to apply after the first one.

## Returns

* [Effect][Effect-type]: the chained effect

## Examples

```lua
desaturate:chain(vignette)
```

## Note

[Setting parameters](Setting-parameters) that have the same name will affect *both effects*.