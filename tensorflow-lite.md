
# how to build

```bash
# use base env is enough
conda install gxx=12.3.0 clang clangxx bazel cmake pkg-config

git clone https://github.com/tensorflow/tensorflow.git --depth=1
# fef54a90b1c2aacd6ec8625be86ff45a51a290a0
cd tensorflow
./configure
# use clang to build
bazel build --verbose_failures -c opt //tensorflow/lite:tensorflowlite # --jobs 4
bazel build --verbose_failures -c opt --config=monolithic tensorflow/lite/delegates/flex:tensorflowlite_flex # --jobs 4
```

## [cross build for android](https://www.tensorflow.org/lite/android/lite_build?hl=zh-cn#%E4%B8%8D%E4%BD%BF%E7%94%A8_docker_%E8%AE%BE%E7%BD%AE%E6%9E%84%E5%BB%BA%E7%8E%AF%E5%A2%83)

```bash
### prepare android sdk
# https://mirrors.cloud.tencent.com/AndroidSDK/
wget https://mirrors.cloud.tencent.com/AndroidSDK/commandlinetools-linux-8512546_latest.zip
unzip commandlinetools-linux-6858069_latest.zip
mkdir android-sdk && cd android-sdk
mkdir cmdline-tools
mv ../cmdline-tools/ cmdline-tools/latest
# https://developer.android.com/tools/sdkmanager
./cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-33" "build-tools;34.0.0" 

### prepare andoid ndk
wget https://dl.google.com/android/repository/android-ndk-r22b-linux-x86_64.zip
unzip android-ndk-r22b-linux-x86_64.zip
wget https://dl.google.com/android/repository/android-ndk-r21e-linux-x86_64.zip
unzip android-ndk-r21e-linux-x86_64.zip

bazel build --verbose_failures -c opt --config=android_arm64 --cpu=arm64-v8a //tensorflow/lite:tensorflowlite # --jobs 4
bazel build --verbose_failures -c opt --config=android_arm64 --cpu=arm64-v8a --config=monolithic tensorflow/lite/delegates/flex:tensorflowlite_flex # --jobs 4
```

- reference: https://blog.seeso.io/building-tensorflow-lite-c-in-android-1c8de1639e1d
