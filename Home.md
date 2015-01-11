# shine

Postprocessing in LÖVE made easy as π.

## Documentation

### Core module:

 * `shine.<effect>()`: Loading effects
 * `effect.<param> = <value>`: Setting parameters
 * `effect(<function>)` and `effect:draw(<function>)`: Applying effects
 * `effect:chain(<other>)`: Chaining effects

### Available effects:

 * `boxblur`: Very fast, but low(ish) quality blur shader
 * `colorgradesimple`: Simple linear color grading of the red, green and blue channel
 * `desaturate`: Desaturation effect with optional tinting
 * `filmgrain`: Film grain/noise overlay
 * `gaussianblur`: Fast(ish), high quality Gaussian blur shader
 * `posterize`: Quantization of color bands
 * `separate_chroma`: Separates red, green and blue colors
 * `vignette`: Hipsters essentials

### Adding your own effects

Howto

### For contributors

How to add your effect to the repository.