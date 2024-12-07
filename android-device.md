- [Connecting to an Android device over SSH](https://gist.github.com/raveenb/ab3217798c827be889b83b584d70b08b)

https://apkpure.com/termux/com.termux/

```bash
pkg install root-repo x11-repo
pkg upgrade
pkg install openssh
passwd
sshd
ip a
pkg search <name>
pkg install <name>
```

# devices

## [Exynos 990](https://en.wikipedia.org/wiki/Exynos)

- SmartPack-Kernel-Manager CPU common config
  - 2 big cores(7, 8): [2002MHz, 2730MHz]:performance
  - 2 middle cores(5, 6): [2002MHz, 2504MHz]: performance
  - 4 little cores(1~4): [442, 2002MHz]: Performance

![image](https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/be4d7e58-8224-4c06-b7f6-0174feca2dd1)
![image](https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/ba03b363-f5cc-4fe3-9425-85b085c287d0)

- [The Samsung Galaxy S20+, S20 Ultra Exynos & Snapdragon Review: Megalomania Devices](https://www.anandtech.com/show/15603/the-samsung-galaxy-s20-s20-ultra-exynos-snapdragon-review-megalomania-devices)
![image](https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/771e8ae3-be6c-45c5-aa5c-506851d961da)

- [how to watch frequently and utilization](https://stackoverflow.com/questions/49117372/how-to-determine-android-gpu-clock)
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
    FILE* ptr;
    signed char ch;
    int end = atoi(argv[1]);

    while(end) {
        // Opening file in reading mode
        ptr = fopen("/sys/devices/platform/18500000.mali/clock", "r");
        // Printing what is written in file
        // character by character using loop.
        while (1) {
            ch = fgetc(ptr);
            // Checking if character is not EOF.
            // If it is EOF stop reading.
            if (ch == '\n') break;
            printf("%c", ch);
        }
        // Closing the file
        fclose(ptr);
        printf("KHz @ ");

        ptr = fopen("/sys/devices/platform/18500000.mali/utilization", "r");
        // Printing what is written in file
        // character by character using loop.
        while (1) {
            ch = fgetc(ptr);
            // Checking if character is not EOF.
            // If it is EOF stop reading.
            if (ch == '\n') break;
            printf("%c", ch);
        }
        printf("%%\n");
        // Closing the file
        fclose(ptr);

        usleep(200*1000);
        end--;
    }
    return 0;
}
```

- [how to change and frozen gpu frequency](https://forum.odroid.com/viewtopic.php?t=7346)
```bash
sudo cat /sys/devices/platform/18500000.mali/dvfs
sudo cat /sys/devices/platform/18500000.mali/dvfs_governor
sudo cat /sys/devices/platform/18500000.mali/dvfs_table
> 800000 702000 572000 455000 377000 260000 156000
su
echo 800000 > /sys/devices/platform/18500000.mali/dvfs_max_lock
echo 800000 > /sys/devices/platform/18500000.mali/dvfs_min_lock
exit
# back to default dynamic freq
echo -1 > /sys/devices/platform/18500000.mali/dvfs_min_lock
echo -1 > /sys/devices/platform/18500000.mali/dvfs_max_lock
```

## [Snapdragon 845](https://www.anandtech.com/show/12420/snapdragon-845-performance-preview)

<img width="662" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/a1bc5cde-216a-4854-9e56-0fd8ef3656c7">

![image](https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/e86d842d-8a84-419d-ae3c-93b2aaccce6e)

[How to enable OpenCl?](https://github.com/termux/termux-packages/issues/16852)

`export LD_LIBRARY_PATH=/vendor/lib64`

can use SmartPack-Kernel-Manager set gpu frequency and watch gpu utilization

<img src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/2b70d7b6-1370-4904-82b9-e5184aa3bae6.png" width="200" height="300">

`sudo ls /sys/devices/platform/soc/5000000.qcom,kgsl-3d0/kgsl/kgsl-3d0`

[Snapdragon 800 series](https://en.wikipedia.org/wiki/Qualcomm_Hexagon#Versions)
<img width="1131" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/e56e9c3d-1392-4c79-9ef3-a75fb356d87f">
<img width="968" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/f55a09b4-6a78-4ed3-9e7c-e8f0c4827260">
<img width="970" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/ec0c3fd1-d5c0-4c8b-8962-b02dbeea530a">

- 目前已知pytorch的 speed_benchmark_torch nnapi后端能够使用hexagon dsp来运行mobilenetv2的uint8量化版本

> Finally, I would like to share the insights we gained by running these models on various mobile devices. The following table summarizes which hardware is selected when the models are executed on the mobile devices we experimented with (8 in total). This shows that the GPU is used in all mobile devices to accelerate the models with Float32. On the other hand, the hardware used depends on the mobile device for the models with Int8. Strictly speaking, the hardware is selected for each operation, but all operations can be executed on the listed hardware for MobileNetV2.
![image](https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/324f5993-1aa2-4c57-965b-dc1884e634bd)

## [Snapdragon 8gen2](https://www.androidauthority.com/snapdragon-8-gen-2-explained-3231826/)

- [Android GPU 负载如何计算？](https://www.zhihu.com/question/37662098/answer/1474163875)

```bash
sudo ls /sys/devices/platform/soc/3d00000.qcom,kgsl-3d0/kgsl/kgsl-3d0/
sudo ls /sys/devices/platform/soc/3d00000.qcom,kgsl-3d0/devfreq/3d00000.qcom,kgsl-3d0/
sudo cat /sys/devices/platform/soc/3d00000.qcom,kgsl-3d0/devfreq/3d00000.qcom,kgsl-3d0/name
sudo ls /sys/class/kgsl/kgsl-3d0/
sudo cat /sys/class/kgsl/kgsl-3d0/gpu_busy_percentage
```

[What are Qualcomm QNN HTP/DSP Delegates? | AI Benchmark Forum (ai-benchmark.net)](https://ai-benchmark.net/index.php?threads/what-are-qualcomm-qnn-htp-dsp-delegates.44/)
> It is only available to members of "verified companies". It's not clear yet which companies will be verified, but it's obvious that free and hobbyist developers are ruled out. Since most android apps originate from those, this will be very detrimental for mobile AI. Moreover, this means that you buy a powerful NPU for a lot of money and then are not allowed to use it (particularly since Qualcomm has obviously stopped to support NNAPI on the NPU in the 8gen2 chipset, see https://browser.geekbench.com/search?k=ml_inference&q=kalama , where NNAPI has roughly same performance as CPU and is much worse than on 8gen1 chipset).

高通！🖕️

## [Snapdragon 888](https://www.anandtech.com/show/16463/snapdragon-888-vs-exynos-2100-galaxy-s21-ultra)

<img width="674" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/0f424d43-5c27-43c8-9b52-59c215997b80">

# performance first glance

- tensorflow lite integrated benchmark tool

```bash
wget https://storage.googleapis.com/tensorflow-nightly-public/prod/tensorflow/release/lite/tools/nightly/latest/android_aarch64_benchmark_model
chmod +x android_aarch64_benchmark_model
wget https://storage.googleapis.com/tensorflow-nightly-public/prod/tensorflow/release/lite/tools/nightly/latest/android_aarch64_benchmark_model_plus_flex
chmod +x android_aarch64_benchmark_model_plus_flex
wget https://github.com/ARM-software/ML-zoo/blob/master/models/image_classification/mobilenet_v2_1.0_224/tflite_uint8/mobilenet_v2_1.0_224_quantized_1_default_1.tflite\?raw\=true -O mobilenet_v2_1.0_224_quantized_1_default_1.tflite
# for arm mali gpu
cp /vendor/lib64/egl/libGLES_mali.so libOpenCL.so
## for samsung Exynos
# cp /vendor/lib64/libion_exynos.so .
LD_LIBRARY_PATH=$PWD ./android_aarch64_benchmark_model --graph=mobilenet_v2_1.0_224_quantized_1_default_1.tflite --num_runs=200 --use_gpu=true
# for qualcomm adreno gpu
LD_LIBRARY_PATH=/vendor/lib64 ./android_aarch64_benchmark_model --graph=mobilenet_v2_1.0_224_quantized_1_default_1.tflite --num_runs=200 --use_gpu=true
```

- pytorch mobile integrated benchmark tool

参见 https://github.com/YingkunZhou/EdgeTransformerPerf/wiki/pytorch

# Utils

- how to flash the latest android (take Xiaomi Mi 8 as an example)
  - https://wiki.lineageos.org/devices/dipper/
  - https://wiki.lineageos.org/devices/dipper/install
  - `fastboot devices` && `adb sideload lineage-20.0-20230824-nightly-dipper-signed.zip`
  - https://wiki.lineageos.org/adb_fastboot_guide
  - https://download.lineageos.org/devices/dipper/builds
- [how to get root permission](https://github.com/topjohnwu/Magisk/releases)
  - [小米手机安装 Magisk 获取 Root 权限指南](https://www.bilibili.com/read/cv22771058/)
- [how to use sudo in termux](https://gist.github.com/SleepTheGod/42db91caca5ef88f18f2149eeef5e29b)
  * first `git clone` and then `pkg install tsu`
- [how to manage CPU and GPU performance and schedule](https://github.com/SmartPack/SmartPack-Kernel-Manager/releases)
- [Caffeine - Keep Screen On](https://apkcombo.com/caffeine-keep-screen-on/moe.zhs.caffeine/)
- [【刷机】全网首发 一加Ace 2 Pro ROOT教程](https://bbs.oneplus.com/thread/1398671999986827270)