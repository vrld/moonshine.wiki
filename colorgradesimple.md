## Description

Simple linear color grading of the red, green and blue channel. Used to emphasize or deemphasize each color channel.

## Requires

* `canvas`
* `shader`

## Parameters

* table `grade`: Grading coefficients for the red, green and blue channel.

## Example

```lua
grading = shine.colorgradesimple()
-- emphasize red channel, keep the green channel and deemphasize the blue channel
grading.grade = {1.2,1.0,.6}
```