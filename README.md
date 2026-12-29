# go-printpixel

This is a go library that provides a simple way to "print" pixels. Similar to olc.

Update 2026:  
Looking back, I had some interesting stuff here, but the goal stated above was never realized.

## Run the demos

The examples show how to put a texture on screen, change individual pixels
and render text with Go, GLFW and OpenGL. Start with [main.go](main.go) for
a small example that displays an image in a fixed-size window.

You need Go with cgo enabled, a C compiler and a graphical session with an
OpenGL 3.3 capable driver. On Ubuntu, install the GLFW build dependencies
with `sudo apt install build-essential libgl1-mesa-dev xorg-dev`. On Windows,
make sure a MinGW-w64 compiler is on your PATH.

From the repository root, build the main program and all five examples, then
open the main window:

```sh
go build . ./examples/...
go run .
```

For an individual demo, change into its directory first. For example:

```sh
cd examples/image
go run .
```

| Directory | What to look for |
| --- | --- |
| [examples/image](examples/image) | Display a PNG and keep its aspect ratio as the window resizes. |
| [examples/graph](examples/graph) | Write a pixel at a time to trace a sine wave. |
| [examples/gol](examples/gol) | Update the full texture on each generation of Conway's Game of Life. |
| [examples/stars](examples/stars) | Draw stars using a texture and additive blending. |
| [examples/text](examples/text) | Load a bitmap font and use custom vertex and fragment shaders. |

The image, stars and text demos read files relative to the working directory.
If a demo cannot find `image.png`, `star.png` or `Regular.fnt`, run it from
the corresponding directory above. In contrast, the main program uses
`@lib/assets/textures/hello.png`. The [path resolver](utils/utils.go) expands
`@lib` to the library root in a source checkout.

## Where to start in the code

* [pkg/window](pkg/window) handles window setup and the update loop.
* [pkg/scene](pkg/scene) contains the layout and graphic components.
* [core](core) provides the lower-level texture, shader and font code.

See [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for asset credits and
[LICENSE](LICENSE) for the Mozilla Public License 2.0.
