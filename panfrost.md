## how to build opengl

- [Panfrost](https://docs.mesa3d.org/drivers/panfrost.html)
- [Compilation and Installation Using Meson](https://docs.mesa3d.org/meson.html)

```bash
conda install meson --yes
conda install mako --yes

meson . build/ -Dvulkan-drivers= -Dgallium-drivers=panfrost -Dllvm=disabled
# meson . build/ -Dvulkan-drivers= -Dgallium-drivers=panfrost -Dllvm=disabled --prefix $HOME/miniforge3/envs/py3.8 -Dplatforms=x11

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

ln -s /usr/include/GL/gl.h $PREFIX/include/GL
ln -s /usr/include/GL/glxproto.h $PREFIX/include/GL/
ln -s /usr/include/GL/glxmd.h $PREFIX/include/GL/
ln -s /usr/include/X11/extensions/dri2tokens.h $PREFIX/include/X11/extensions
ln -s /usr/include/X11/extensions/dri2proto.h $PREFIX/include/X11/extensions

ln -s /usr/include/KHR $PREFIX/include/
ln -s /usr/include/EGL $PREFIX/include/
```

Q: [how to run mnn opengl backend on linux?](https://github.com/alibaba/MNN/issues/413)

- [GPU Acceleration with ARM Mali Panfrost](http://docs.linuxfactory.or.kr/guides/gpu_panfrost.html)
- [Perfetto Profiler Now Supports Mali GPU Hardware Counters via Panfrost](https://www.cnx-software.com/2020/08/23/perfetto-profiler-now-supports-mali-gpu-hardware-counters-via-panfrost/)
- [Panfrost performance counters with Perfetto](https://www.collabora.com/news-and-blog/blog/2020/08/21/panfrost-performance-counters-with-perfetto/)
- [Profiling virtualized GPU acceleration with Perfetto](https://www.collabora.com/news-and-blog/blog/2021/04/22/profiling-virtualized-gpu-acceleration-with-perfetto/)
- [The Panfrost Driver PPT](https://freebsdfoundation.org/wp-content/uploads/2021/08/The-Panfrost-Driver.pdf)
- https://bakhi.github.io/mobileGPU/panfrost/
- [Valhall v10 "CSF" support branch—for Mali G710/G610.](https://gitlab.com/panfork/mesa)


## how to build panfrost vulkan(panvk)

- [尝鲜 ARM Mali 开源 Vulkan 驱动 panvk](https://zhuanlan.zhihu.com/p/480270449)

```bash
git clone https://gitlab.freedesktop.org/mesa/mesa.git --depth=1
sudo apt install meson libdrm-dev
pip install mako # sudo apt install python3-mako
cd mesa
meson build-vulkan -Dgles1=disabled -Dgles2=disabled -Degl=disabled -Dplatforms= -Dglx=disabled -Dgallium-drivers=panfrost -Dvulkan-drivers=panfrost # -Db_ndebug=true
ninja -C build-vulkan -j12
find -name libvulkan_panfrost.so
# how to use
export VK_ICD_FILENAMES=$HOME/work/mesa/build-vulkan/src/panfrost/vulkan/panfrost_devenv_icd.aarch64.json
# PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 <cmd>
PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1 vulkaninfo | less
```