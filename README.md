<div align="center">

# 💡 2D Ray Tracing

**Grab the light and watch the shadow move.**

A small C program that simulates basic, incomplete 2D ray tracing with SDL2.

![Yellow rays spreading from a light source and stopping at a white disc that casts a shadow](assets/screenshots/banner_1.png)

</div>

This was built as a learning project to better understand ray casting and simulation loops in C.

## Features

- **500 rays, all around.** They leave the light source in every direction across a 1200×800 window.
- **Real-time shadows.** Rays stop when they hit the white disc, which bounces up and down on its own.
- **You hold the lamp.** Drag with a mouse button held to move the light.

## Build and run

You need GCC, Make and the SDL2 development library (`libsdl2-dev` on Ubuntu or Debian).

```sh
git clone https://github.com/jonathan-is-working/ray-tracing-c.git
cd ray-tracing-c
make
./raytracing
```

Close the window to quit.
