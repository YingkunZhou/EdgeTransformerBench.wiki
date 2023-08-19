# linux

- [Images 23.08.04-rpardini-369](https://github.com/rpardini/armbian-release/releases/tag/23.08.04-rpardini-369)

## utils

- [activate the Cooling Fan in VIM3](https://forum.khadas.com/t/activating-the-cooling-fan-in-vim3-running-libreelec/5097?page=2)

use oowow, enter shell:

  - enable fan

```bash
i2cset -y 0 0x18 0x88 3 b # max speed
i2cset -y 0 0x18 0x88 2 b # mid
i2cset -y 0 0x18 0x88 1 b # low
```

  - disable fan

```bash
i2cset -y 0 0x18 0x88 0 b
```

- [Max out the Vim3 performance (Optional)](https://forum.khadas.com/t/guide-best-option-for-armbian-afterburner-image-by-monkablyat/19261)

```bash
alias performance="echo performance | sudo tee /sys/bus/cpu/devices/cpu[02]/cpufreq/scaling_governor /sys/class/devfreq/ffe40000.gpu/governor"
alias ondemand="echo ondemand | sudo tee /sys/bus/cpu/devices/cpu[02]/cpufreq/scaling_governor && echo simple_ondemand | sudo tee /sys/class/devfreq/ffe40000.gpu/governor"
alias powersave="echo powersave | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor /sys/class/devfreq/ffe40000.gpu/governor"
```

## Mali-G52

- [Mali-G52](https://developer.arm.com/Processors/Mali-G52)

- [GPU activity](https://developer.arm.com/documentation/102750/0104/GPU-activity)

- [PanfrostLima](https://wiki.debian.org/PanfrostLima)

The Panfrost driver on Mali-G52 is conformant for OpenGL ES 3.1. However, OpenGL ES on other hardware is non-conformant, as per the official documentation. OpenGL 3.1 support is work-in-progress and non-conformant.

Both the Panfrost and Lima drivers are included in Mesa and should work out-of-the-box after installing the relevant packages (which are, in practice, libglx-mesa0 and libgl1-mesa-dri).

OpenCL support is not implemented yet. Hardware video acceleration is not within the scope of the Panfrost or Lima drivers.

```bash
$ sudo dmesg | grep panfrost
[sudo] password for albert: 
[    7.787988] panfrost ffe40000.gpu: clock rate = 24000000
[    7.788061] panfrost ffe40000.gpu: error -ENODEV: _opp_set_regulators: no regulator (mali) found
[    7.800299] panfrost ffe40000.gpu: mali-g52 id 0x7212 major 0x0 minor 0x0 status 0x0
[    7.809936] panfrost ffe40000.gpu: features: 00000000,00000cf7, issues: 00000000,00000400
[    7.825795] panfrost ffe40000.gpu: Features: L2:0x07110206 Shader:0x00000000 Tiler:0x00000809 Mem:0x1 MMU:0x00002830 AS:0xff JS:0x7
[    7.862762] panfrost ffe40000.gpu: shader_present=0x3 l2_present=0x1
[    7.878129] [drm] Initialized panfrost 1.2.0 20180908 for ffe40000.gpu on minor 1
```

- first performace

```bash
$ glmark2
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      Panfrost
    GL_RENDERER:    Mali-G52 (Panfrost)
    GL_VERSION:     3.1 Mesa 22.3.6
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 802 FrameTime: 1.248 ms
[build] use-vbo=true: FPS: 897 FrameTime: 1.115 ms
[texture] texture-filter=nearest: FPS: 812 FrameTime: 1.232 ms
[texture] texture-filter=linear: FPS: 817 FrameTime: 1.224 ms
[texture] texture-filter=mipmap: FPS: 818 FrameTime: 1.223 ms
[shading] shading=gouraud: FPS: 738 FrameTime: 1.355 ms
[shading] shading=blinn-phong-inf: FPS: 742 FrameTime: 1.348 ms
[shading] shading=phong: FPS: 600 FrameTime: 1.669 ms
[shading] shading=cel: FPS: 664 FrameTime: 1.507 ms
[bump] bump-render=high-poly: FPS: 455 FrameTime: 2.201 ms
[bump] bump-render=normals: FPS: 1047 FrameTime: 0.955 ms
[bump] bump-render=height: FPS: 1015 FrameTime: 0.986 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 580 FrameTime: 1.726 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 306 FrameTime: 3.276 ms
[pulsar] light=false:quads=5:texture=false: FPS: 704 FrameTime: 1.421 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 283 FrameTime: 3.537 ms
[desktop] effect=shadow:windows=4: FPS: 753 FrameTime: 1.329 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 255 FrameTime: 3.931 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 260 FrameTime: 3.851 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 311 FrameTime: 3.220 ms
[ideas] speed=duration: FPS: 385 FrameTime: 2.604 ms
[jellyfish] <default>: FPS: 492 FrameTime: 2.033 ms
[terrain] <default>: FPS: 59 FrameTime: 17.003 ms
[shadow] <default>: FPS: 451 FrameTime: 2.217 ms
[refract] <default>: FPS: 112 FrameTime: 8.938 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 640 FrameTime: 1.563 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 633 FrameTime: 1.580 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 640 FrameTime: 1.564 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 623 FrameTime: 1.606 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 633 FrameTime: 1.582 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 635 FrameTime: 1.577 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 612 FrameTime: 1.636 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 630 FrameTime: 1.588 ms
=======================================================
                                  glmark2 Score: 587 
=======================================================
```

```bash
$ glmark2-es2
=======================================================
    glmark2 2023.01
=======================================================
    OpenGL Information
    GL_VENDOR:      Panfrost
    GL_RENDERER:    Mali-G52 (Panfrost)
    GL_VERSION:     OpenGL ES 3.1 Mesa 22.3.6
    Surface Config: buf=32 r=8 g=8 b=8 a=8 depth=24 stencil=0 samples=0
    Surface Size:   800x600 windowed
=======================================================
[build] use-vbo=false: FPS: 832 FrameTime: 1.202 ms
[build] use-vbo=true: FPS: 941 FrameTime: 1.063 ms
[texture] texture-filter=nearest: FPS: 891 FrameTime: 1.122 ms
[texture] texture-filter=linear: FPS: 901 FrameTime: 1.110 ms
[texture] texture-filter=mipmap: FPS: 912 FrameTime: 1.097 ms
[shading] shading=gouraud: FPS: 795 FrameTime: 1.259 ms
[shading] shading=blinn-phong-inf: FPS: 779 FrameTime: 1.285 ms
[shading] shading=phong: FPS: 649 FrameTime: 1.543 ms
[shading] shading=cel: FPS: 712 FrameTime: 1.406 ms
[bump] bump-render=high-poly: FPS: 474 FrameTime: 2.112 ms
[bump] bump-render=normals: FPS: 1111 FrameTime: 0.901 ms
[bump] bump-render=height: FPS: 1078 FrameTime: 0.928 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 579 FrameTime: 1.730 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 306 FrameTime: 3.276 ms
[pulsar] light=false:quads=5:texture=false: FPS: 786 FrameTime: 1.273 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 286 FrameTime: 3.505 ms
[desktop] effect=shadow:windows=4: FPS: 761 FrameTime: 1.315 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 271 FrameTime: 3.691 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 271 FrameTime: 3.692 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 321 FrameTime: 3.117 ms
[ideas] speed=duration: FPS: 390 FrameTime: 2.566 ms
[jellyfish] <default>: FPS: 503 FrameTime: 1.989 ms
[terrain] <default>: FPS: 60 FrameTime: 16.862 ms
[shadow] <default>: FPS: 466 FrameTime: 2.147 ms
[refract] <default>: FPS: 120 FrameTime: 8.389 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 733 FrameTime: 1.365 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 722 FrameTime: 1.387 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 728 FrameTime: 1.374 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 734 FrameTime: 1.364 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 647 FrameTime: 1.548 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 730 FrameTime: 1.370 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 728 FrameTime: 1.374 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 635 FrameTime: 1.576 ms
=======================================================
                                  glmark2 Score: 630 
=======================================================
```

### MISC

- [panvk: Drop support for Midgard](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/16915)
- [mali gpu wikipedia](https://en.wikipedia.org/wiki/Mali_(processor))
The Lima and Panfrost FOSS drivers

See also: Free and open-source device drivers: graphics § ARM

On January 21, 2012, Phoronix reported that Luc Verhaegen was driving a reverse-engineering attempt aimed at the Mali series of GPUs, specifically the Mali 200 and Mali 400 versions. The project was known as Lima and targeted support for OpenGL ES 2.0.[117] The reverse-engineering project was presented at FOSDEM, February 4, 2012,[118][119] followed by the opening of a website[120] demonstrating some renders. On February 2, 2013, Verhaegen demonstrated Quake III Arena in timedemo mode, running on top of the Lima driver.[121] In May 2018, a Lima developer posted the driver for inclusion in the Linux kernel.[122] In May 2019, the Lima driver became part of the mainline Linux kernel.[123] The Mesa userspace counterpart was merged at the same time. It currently supports [OpenGL ES](https://en.wikipedia.org/wiki/OpenGL_ES) 1.1, 2.0 and parts of Desktop OpenGL 2.1, and the fallback emulation in MESA provides full support for graphical desktop environments.[124]

Panfrost is a reverse-engineered driver effort for Mali Txxx (Midgard) and Gxx (Bifrost) GPUs. Introducing Panfrost[125] talk was presented at X.Org Developer's Conference 2018. As of May 2019, the Panfrost driver is part of the mainline Linux kernel.[126] and MESA. Panfrost supports [OpenGL ES](https://en.wikipedia.org/wiki/OpenGL_ES) 2.0, 3.0 and 3.1, as well as [OpenGL](https://en.wikipedia.org/wiki/OpenGL) 3.1.[[127]](https://en.wikipedia.org/wiki/Mali_(processor)#cite_note-127)
