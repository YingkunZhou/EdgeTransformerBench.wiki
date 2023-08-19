
- [Panfrost](https://docs.mesa3d.org/drivers/panfrost.html)

```bash
conda install meson --yes
conda install mako --yes

meson . build/ -Dvulkan-drivers= -Dgallium-drivers=panfrost -Dllvm=disabled
# meson . build/ -Dvulkan-drivers= -Dgallium-drivers=panfrost -Dllvm=disabled --prefix $HOME/lib -Dplatforms=x11

conda install libdrm --yes
# only needed for wayland
conda install wayland-scanner --yes
conda install wayland-protocols --yes
conda install libxshmfence-devel-cos7-aarch64 --yes
export PREFIX=$HOME/miniforge3/envs/py3.8
cp $PREFIX/aarch64-conda-linux-gnu/sysroot/usr/lib64/pkgconfig/xshmfence.pc $PREFIX/lib/pkgconfig/
vim $PREFIX/lib/pkgconfig/xshmfence.pc
conda install libxxf86vm-devel-cos7-aarch64 --yes
cp $PREFIX/aarch64-conda-linux-gnu/sysroot/usr/lib64/pkgconfig/xxf86vm.pc $PREFIX/lib/pkgconfig/
vim $PREFIX/lib/pkgconfig/xxf86vm.pc
conda install libxrandr-devel-cos7-aarch64 --yes
cp $PREFIX/aarch64-conda-linux-gnu/sysroot/usr/lib64/pkgconfig/xrandr.pc $PREFIX/lib/pkgconfig/
vim $PREFIX/lib/pkgconfig/xrandr.pc

ln -s /usr/include/GL/gl.h ~/miniforge3/envs/py3.8/include/GL
ln -s /usr/include/GL/glxproto.h ~/miniforge3/envs/py3.8/include/GL/
ln -s /usr/include/GL/glxmd.h ~/miniforge3/envs/py3.8/include/GL/
ln -s /usr/include/X11/extensions/dri2tokens.h ~/miniforge3/envs/py3.8/include/X11/extensions
ln -s /usr/include/X11/extensions/dri2proto.h ~/miniforge3/envs/py3.8/include/X11/extensions


ln -s /usr/include/KHR ~/miniforge3/envs/py3.8/include/
ln -s /usr/include/EGL ~/miniforge3/envs/py3.8/include/
```
