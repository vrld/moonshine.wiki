# shine

Postprocessing in LÖVE made easy as π.

## Documentation

### Core module:

 * `shine.<effect>()`: [Creating effects](Creating-effects)
 * `Effect`: [Effect type](Effect)
  * `effect.<param> = <value>`: [Setting parameters](Setting-parameters)
  * `effect(<function>)` and `effect:draw(<function>)`: [Applying effects](Effect:draw)
  * `effect:chain(<other>)`: [Chaining effects](Effect:chain)

### Available effects:

 * [`boxblur`](boxblur): Very fast, but low(ish) quality blur shader
 * [`colorgradesimple`](colorgradesimple): Simple linear color grading of the red, green and blue channel
 * [`desaturate`](desaturate): Desaturation effect with optional tinting
 * [`filmgrain`](filmgrain): Film grain/noise overlay
 * [`gaussianblur`](gaussianblur): Fast(ish), high quality Gaussian blur shader
 * [`posterize`](posterize): Quantization of color bands
 * [`separate_chroma`](separate_chroma): Separates red, green and blue colors
 * [`vignette`](vignette): Hipsters essentials

### Creating your own effects

[Howto](Creating-Effects) (tbd)

### For contributors

[How to add your effect to the repository](Adding-Effects) (tbd)