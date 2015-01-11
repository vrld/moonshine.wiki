## Synopsis

`Effect(func)`

`Effect:draw(func)`

Applies the effect.

## Parameters

* function `func`: Function containing code to be drawn

## Returns

* Nothing

## Examples

```lua
blur(function()
    love.graphics.draw(img, 0,0)
end)
```

```lua
blur:draw(function()
    love.graphics.draw(img, 0,0)
end)
```