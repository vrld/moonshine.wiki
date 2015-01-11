## Description

Fast(ish), high quality blur effect.

## Requires

* `canvas`
* `shader`

## Parameters

* number `sigma`: "size" (does *not* correspond to pixels!) of the blurring. Set sparingly (see below)

## Warning

Each time you set `sigma`, **shine** will compile a new shader. So do it once and leave it be.