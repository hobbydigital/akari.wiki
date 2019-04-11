The Akari is able to render 2D and 3D graphics at Full HD. It uses the Raylib library, which can be used with C and CPython (and a few other languages).

Despite being primarily text based, when you want to create graphics, the Akari has many advantages over a conventional system and the desktop paradigm. Standardizing the display resolution and requiring all graphical applications to fill the framebuffer makes creating graphics a lot easier on the Akari platform...


## Pixel Art

To look its best, pixel art needs to fill the display with perfect scaling (where each soft pixel is rendered as a perfect `n * n` square of hard pixels). That is basically impossible, unless both the height and the width of the graphical buffer can be multiplied by some integer to produce a new buffer that is the exact height and width of the viewport.

Knowing the the display has a resolution of 1920 by 1080 allows pixel art to be created at a wide range of lower resolutions, without interpolation, stretching, cropping, black-bars et cetera.

### Graphics Modes

In the following table, the integers in the Multiplier columns represents the width (and height) of each soft pixel in hard pixels. The other columns contain the width and height of the effective resolution in pixels.

| Multiplier | Width | Height |   | Multiplier | Width | Height |   | Multiplier | Width | Height |
| :---:      | :---: | :---:  |---| :---:      | :---: | :---:  |---| :---:      | :---: | :---:  |
|  1         | 1920  | 1080   |   |  2         |  960  |  540   |   |  3         |  640  |  360   |
|  4         |  480  |  270   |   |  5         |  384  |  216   |   |  6         |  320  |  180   |
|  8         |  240  |  135   |   |  10        |  192  |  108   |   |  12        |  160  |   90   |
|  15        |  128  |   72   |   |  20        |   96  |   54   |   |  24        |   80  |   45   |

**Note:** There are even lower resolutions possible, but they use very high multipliers (like 30, 40 and 60).


## User Interfaces

Creating a single user interface to fit almost arbitrary viewport resolutions, from a cheap phone held vertically, to a 4K TV, is basically impossible. Web developers will often use three or four thresholds, (one for phones, one for tablets et cetera), creating different interfaces for each. They then still have to use adaptive techniques to adjust the interface to fit the exact dimensions of the viewport.

Knowing the exact resolution of the viewport in advance makes it much easier to create beautiful interfaces, where each component is laid out exactly the same way for everyone.


## Typography

It is potentially possible to render books on the Akari that use fixed typography set within regular pages, with pairs of pages placed side by side. So long as a reasonably large font is used (so it does not need to be enlarged), the normal concerns about text reflow, or finding images that can adapt to different viewports, are non-existent.

It is a current ambition to build a reader application for community documentation that uses fixed typography.

## The Little Things

Knowing other small details of the target system (like not needing to support touch input and all the gestures, or not needing to supply separate versions of your icons for retina displays) also hugely simplifies sharing.
