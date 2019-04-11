Instead of X11, Apex uses Raylib (which draws straight to the framebuffer) to provide an API for rendering graphics.

Raylib is a mature library for developing (2D and 3D) games with C (and C++), with bindings for CPython (and a few other scripting languages). The library is heavily inspired by the Borland Graphics Interface, providing an old school API that is optimized for creating video games from scratch.

The operating system also bundles Python Prompt Toolkit (PPT), which makes it much easier to build custom shells (with multiline editing, dropdown menus, syntax highlighting et cetera) and full console applications like tmux and vim.

Starting with Raspbian Lite gives us an optimized and properly supported operating system, without a clunky desktop environment or any bloated desktop applications, so everything will run perfectly on the Akari hardware.

When rendering graphics, the performance will be relatively unimpressive by modern standards, but the graphical layer is specifically there for the community to demonstrate what they can achieve under the same limitations that the rest of the community embrace and appreciate. We expect that most Akari owners will collect and play games purely for fun, but even then, the hardware limitations are an essential feature of those games as creative works, and as a source of inspiration for other members of the community.

**Note:** The 1920×1080 resolution can be evenly divided along both dimensions by a wide range of integers (1, 2, 3, 4, 5, 6, 8, 10, 12 15, 20, 24, 30 et cetera). That allows pixel art to be rendered at a lower resolution, then multiplied by an integer, to fill the screen with pixel perfect scaling.

Apex allows a system with the power of a RaspberryPi to provide a high definition interface that is fast and responsive, and able to run a wide range of 2D and 3D applications.

We continue to support CPython (but not Sketch), and have added C and ARM64 Assembly to the stack. Raylib can be used with C and CPython. Prompt Toolkit only works with Python, but that should be fine for console applications (and CPython can use modules written in C, if performance is an issue).
