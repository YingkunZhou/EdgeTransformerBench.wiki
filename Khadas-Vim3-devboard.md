# linux

- [Images 23.08.04-rpardini-369](https://github.com/rpardini/armbian-release/releases/tag/23.08.04-rpardini-369)

## Mali-G52

- [PanfrostLima](https://wiki.debian.org/PanfrostLima)

The Panfrost driver on Mali-G52 is conformant for OpenGL ES 3.1. However, OpenGL ES on other hardware is non-conformant, as per the official documentation. OpenGL 3.1 support is work-in-progress and non-conformant.

Both the Panfrost and Lima drivers are included in Mesa and should work out-of-the-box after installing the relevant packages (which are, in practice, libglx-mesa0 and libgl1-mesa-dri).

OpenCL support is not implemented yet. Hardware video acceleration is not within the scope of the Panfrost or Lima drivers.