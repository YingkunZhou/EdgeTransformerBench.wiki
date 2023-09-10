# how to get onnxruntime

```bash
git clone https://github.com/microsoft/onnxruntime.git --depth=1
cd onnxruntime
git submodule update --init --recursive
```


# [Build ONNX Runtime for inferencing](https://onnxruntime.ai/docs/build/inferencing.html)

well, I prefer to use clang to build

```bash
export CC=clang
export CXX=clang++
export CPLUS_INCLUDE_PATH=$HOME/miniforge3/include # for zlib.h header file
# simple build for cpu without python
./build.sh --config RelWithDebInfo --build_shared_lib --parallel --compile_no_warning_as_error --skip_submodule_sync --skip_tests
```