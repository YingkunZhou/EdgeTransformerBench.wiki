
# [Build ONNX Runtime for inferencing](https://onnxruntime.ai/docs/build/inferencing.html)

well, I prefer to use clang to build

```bash
export CC=clang
export CXX=clang++
# simple build for cpu without python
./build.sh --config RelWithDebInfo --build_shared_lib --parallel --compile_no_warning_as_error --skip_submodule_sync --skip_tests
```