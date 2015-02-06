# shine

Postprocessing in LÖVE made easy as π.

## Documentation

### Core module:

 * [`shine.<effect>()`](Creating-effects): Creating effects
 * [`Effect`](Effect-type): Effect type
  * [`effect.<param> = <value>`](Setting-parameters): Setting parameters
  * [`effect(<function>)`](Effect-draw) and [`effect:draw(<function>)`](Effect-draw): Applying effects
  * [`effect:chain(<other>)`](Effect-chain): Chaining effects

### Available effects:

Each file in this repository corresponds to an effect:

 * [`boxblur`](boxblur): Very fast, but low(ish) quality blur shader
 * [`colorgradesimple`](colorgradesimple): Simple linear color grading of the red, green and blue channel
 * [`desaturate`](desaturate): Desaturation effect with optional tinting
 * [`filmgrain`](filmgrain): Film grain/noise overlay
 * [`gaussianblur`](gaussianblur): Fast(ish), high quality Gaussian blur shader
 * [`posterize`](posterize): Quantization of color bands
 * [`separate_chroma`](separate_chroma): Separates red, green and blue colors
 * [`sketch`](sketch): Sketched drawing style
 * [`vignette`](vignette): Hipsters essentials

### Creating your own effects

[Howto](Creating-own-effects) (tbd)

### For contributors

[How to add your effect to the repository](Adding-Effects) (tbd)