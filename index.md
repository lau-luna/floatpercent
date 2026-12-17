# floatpercent

## Description
Spawn floating clients (windows) in an absolute position (or centered)
on the screen, with pixel or percent size.
Supports different monitors and resolutions.

Comparison with other similar patches (credits to their ideas):

* [center](../center/): offers floating and centering but not sizing.
* [floatrules](../floatrules/): offers floating and sizing, but it has absolute positioning
in pixels, so centering requires arithmetic with your resolution.

As for now, this patch does not add the `floatborderpx` rule for custom
border size on floating windows. 
I did not consider it fundamental for my use case, but might be added on 
a future release if requested.

## Usage
Requires `isfloating` rule to be set to `1`.

Four fields are added to `rules[]` after monitor in `config.def.h`:

```c
/* class            instance    title       tags mask     isfloating   monitor  float x,y,w,h */
{ "pavucontrol",    NULL,       NULL,       0,            1,           -1,      -1,-1,"35%","70%" },
```

In this example, the `pavucontrol` window is spawned floating, centered
horizontally and vertically, and with the size of `35%` of the screen width 
and `70%` of the screen height.

* `x`, `y`: `-1` centers the client on that axis, any other numeric value
is an absolute position in pixels.
* `w`, `h`: a string of a number and a unit:
    * `"50%"` percentage of the monitor's width/height.
    * `"1000p"` absolute size in pixels.
    * `NULL` leave this dimension unchanged.

## Download
* [dwm-floatpercent-20261217-ab7a337.diff](dwm-floatpercent-20261217-ab7a337.diff)

## Author
* Lautaro Luna - <lautaroluna@protonmail.com>
