

```bash
# use conda gcc
export CC=$HOME/miniforge3/bin/gcc
export CXX=$HOME/miniforge3/bin/g++
./lite/tools/build_linux.sh \                                                                                    
 --arch=armv8 \
 --with_extra=ON \
 --toolchain=gcc
```

```bash
export PDLITE_INC=$HOME/work/Paddle-Lite/build.lite.linux.armv8.gcc/inference_lite_lib.armlinux.armv8/cxx/include
export PDLITE_LIB=$HOME/work/Paddle-Lite/build.lite.linux.armv8.gcc/inference_lite_lib.armlinux.armv8/cxx/lib
g++ -O3 -o pdlite_perf pdlite_perf.cpp utils.cpp  -std=c++17 -I$PDLITE_INC  -L$PDLITE_LIB -lpaddle_light_api_shared `pkg-config --cflags --libs opencv4`
LD_LIBRARY_PATH=$PDLITE_LIB ./pdlite_perf --only-test=efficientformerv2_s0 #2>/dev/null
```

## [how to convert model](https://www.paddlepaddle.org.cn/documentation/docs/zh/develop/guides/model_convert/convert_with_x2paddle_cn.html)

### pytorch -> onnx -> pdlite ❓

use a x86-64 machine to convert the model, in order to avoid building paddlepaddle...
- [x2paddle](https://pypi.org/project/x2paddle/#description): `pip install x2paddle`
- [paddlepaddle](https://pypi.org/project/paddlepaddle/#description): `pip install paddlepaddle`
  - https://github.com/PaddlePaddle/X2Paddle
- paddlelite
```bash
conda install patchelf
git clone --depth=1 https://github.com/PaddlePaddle/Paddle-Lite.git
# conda gcc/g++ 12.3.0 doesn't work!
export CC=/usr/bin/gcc
export CXX=/usr/bin/g++ 
export CXXFLAGS="-Wno-error=array-bounds -Wno-error=pessimizing-move"
# $HOME/miniforge3/envs/py3.8/lib/python3.8/site-packages/setuptools/_vendor/packaging/version.py:196
# version = '0.0+e241420'
cd Paddle-Lite
./lite/tools/build_linux.sh --arch=x86 --with_python=ON --with_extra=ON
# cd build*
# make publish_inference
```

or:
`pip install paddlelite --force-reinstall`
is easiest but will report warning:
`warning: the version of opt that transformed this model is not consistent with current Paddle-Lite version.`

### pytorch -> pdlite ❌

