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