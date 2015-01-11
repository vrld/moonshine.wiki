Object used for drawing sweet post-processing effects

## Constructor

* [`shine.<effect>`](Creating-effects)

## Functions

* [`effect.<param> = <value>`](Setting-parameters): Setting parameters
* [`effect(<function>)`](Effect:draw) and [`effect:draw(<function>)`](Effect:draw): Applying effects
* [`effect:chain(<other>)`](Effect:chain): Chaining effects

## Examples

```lua
local shine = require 'shine'

function love.load()
    blur = shine.gaussianblur{sigma=2}
    img = love.graphics.newImage("haddaway.jpg")
end

function love.draw()
    blur(function()
        love.graphics.draw(img, 0,0)
    end)
end
```