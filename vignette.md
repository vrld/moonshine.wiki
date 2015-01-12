## Description

Darken the screen towards the edges.
Effectively combined with [desaturate](desaturate) and [filmgrain](filmgrain) to achieve a very hip vintage look.


## Requires

* `canvas`
* `shader`

## Parameters

* number `radius`: Radius of the non-darkened area (0 = darken whole screen, 1 = darken edges only, 2 = ???)
* number `softness`: Smoothness of the darkening gradient (0 = hard edge, 0.5 = soft edge, 1 = ???)
* number `opacity`: Visibility of the vignette (0 = invisible, 1 = opaque)

## Note

Only works reliably if you **actively draw** a background.

For example, this will not work as expected:
```lua
function love.load()
    love.graphics.setBackgroundColor(217,36,105)
    -- ...
end

function love.draw()
    vignette(function()
        draw_entities_on_a_pink_background()
    end)
end
``` 
Actively drawing the pink background fixes the issue:
```lua
function love.draw()
    vignette(function()
        love.graphics.setColor(217,36,105)
        love.graphics.rectangle('fill', 0,0, love.graphics.getWidth(), love.graphics.getHeight())
        love.graphics.setColor(255,255,255)
        draw_entities_on_a_pink_background()
    end)
end
```