## Description

Sketched drawing style. Works by randomly displacing pixels and looks best on polygonal drawings. For best results apply multiple times with different `amp` values and overdraw with original polygonal drawing.

## Requires

* `canvas`
* `shader`

## Parameters

* number `amp`: Magnitude of displacement
* number `screen_center_x`: Displace relative to this `x` coordinate (for camera movement, "live" drawing, ...)
* number `screen_center_y`: Displace relative to this `y` coordinate