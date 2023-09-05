
# how to build

```bash
git clone https://github.com/tensorflow/tensorflow.git --depth=1
cd tensorflow
./configure
# use clang to build
bazel build --verbose_failures -c opt //tensorflow/lite:tensorflowlite # --jobs 4
bazel build --verbose_failures -c opt --config=monolithic tensorflow/lite/delegates/flex:tensorflowlite_flex # --jobs 4
```

## cross build for android

```bash
bazel build --verbose_failures -c opt --config=android_arm64 --cpu=arm64-v8a //tensorflow/lite:tensorflowlite # --jobs 4
bazel build --verbose_failures -c opt --config=android_arm64 --cpu=arm64-v8a --config=monolithic tensorflow/lite/delegates/flex:tensorflowlite_flex # --jobs 4
```