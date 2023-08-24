# Linux

- [Images 23.08.18-rpardini-426](https://github.com/rpardini/armbian-release/releases/tag/23.08.18-rpardini-426)

## utils

- [Max out the Edge2 performance (Optional)](https://forum.khadas.com/t/guide-best-option-for-armbian-afterburner-image-by-monkablyat/19261)

```bash
alias performance="echo performance | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor /sys/class/devfreq/dmc/governor /sys/class/devfreq/fb000000.gpu/governor"
alias ondemand="echo ondemand | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor && echo dmc_ondemand | sudo tee /sys/class/devfreq/dmc/governor && echo simple_ondemand | sudo tee /sys/class/devfreq/fb000000.gpu/governor"
alias powersave="echo powersave | sudo tee /sys/bus/cpu/devices/cpu[046]/cpufreq/scaling_governor /sys/class/devfreq/dmc/governor /sys/class/devfreq/fb000000.gpu/governor"
```

- [Edge2 Cooling Fan](https://docs.khadas.com/products/sbc/edge2/add-ons/cooling-fan)

```bash
alias fanon="echo 30 | sudo tee /sys/class/fan/trigger_temp_low && echo 40 | sudo tee /sys/class/fan/trigger_temp_mid && echo 50 | sudo tee /sys/class/fan/trigger_temp_high"
```

## CPU

### Cortex-a76

```bash
$ taskset -c 4 ./mnn_perf                
Creating MNN Interpreter: efficientformerv2_s0
The device support i8sdot:1, support fp16:1, support i8mm: 0
(index: 985,  score: 11.719070), (index: 644,  score: 4.942233), (index: 309,  score: 3.837214), 
[132 iters] min = 151.70ms max = 152.20ms median = 152.05ms mean = 151.84ms mean = 152.03ms
Creating MNN Interpreter: efficientformerv2_s1
(index: 985,  score: 13.267050), (index: 984,  score: 4.345687), (index: 308,  score: 4.289116), 
[85 iters] min = 235.65ms max = 236.27ms median = 235.73ms mean = 235.80ms mean = 235.99ms
Creating MNN Interpreter: efficientformerv2_s2
(index: 985,  score: 12.623688), (index: 22,  score: 3.934839), (index: 309,  score: 3.621716), 
[49 iters] min = 415.01ms max = 415.69ms median = 415.14ms mean = 415.21ms mean = 415.40ms
Creating MNN Interpreter: SwiftFormer_XS
(index: 985,  score: 11.777540), (index: 883,  score: 4.872621), (index: 309,  score: 4.720006), 
[99 iters] min = 203.27ms max = 203.75ms median = 203.32ms mean = 203.38ms mean = 203.57ms
Creating MNN Interpreter: SwiftFormer_S
(index: 985,  score: 13.017500), (index: 720,  score: 4.264023), (index: 89,  score: 4.236666), 
[67 iters] min = 299.78ms max = 300.14ms median = 299.92ms mean = 299.92ms mean = 300.11ms
Creating MNN Interpreter: SwiftFormer_L1
(index: 985,  score: 13.600887), (index: 310,  score: 4.213078), (index: 309,  score: 4.000207), 
[45 iters] min = 453.67ms max = 454.24ms median = 453.92ms mean = 453.85ms mean = 454.04ms
Creating MNN Interpreter: EMO_1M
(index: 985,  score: 9.835707), (index: 309,  score: 4.373645), (index: 310,  score: 3.886256), 
[155 iters] min = 129.37ms max = 129.66ms median = 129.49ms mean = 129.45ms mean = 129.64ms
Creating MNN Interpreter: EMO_2M
(index: 985,  score: 9.492629), (index: 309,  score: 3.385969), (index: 308,  score: 3.221591), 
[103 iters] min = 195.01ms max = 195.37ms median = 195.25ms mean = 195.12ms mean = 195.31ms
Creating MNN Interpreter: EMO_5M
(index: 985,  score: 9.188762), (index: 883,  score: 2.813849), (index: 872,  score: 2.550485), 
[60 iters] min = 337.96ms max = 338.39ms median = 338.16ms mean = 338.13ms mean = 338.31ms
Creating MNN Interpreter: EMO_6M
(index: 985,  score: 9.295821), (index: 309,  score: 2.286871), (index: 308,  score: 2.279376), 
[56 iters] min = 359.29ms max = 359.92ms median = 359.31ms mean = 359.42ms mean = 359.60ms
Creating MNN Interpreter: edgenext_xx_small
(index: 985,  score: 10.561434), (index: 309,  score: 5.250806), (index: 310,  score: 4.911592), 
[180 iters] min = 111.04ms max = 111.87ms median = 111.07ms mean = 111.19ms mean = 111.43ms
Creating MNN Interpreter: edgenext_x_small
(index: 985,  score: 9.692822), (index: 309,  score: 4.415436), (index: 308,  score: 3.541662), 
[93 iters] min = 216.81ms max = 218.19ms median = 216.94ms mean = 217.03ms mean = 217.28ms
Creating MNN Interpreter: edgenext_small
(index: 985,  score: 12.133100), (index: 309,  score: 4.457827), (index: 308,  score: 3.973910), 
[47 iters] min = 427.40ms max = 428.24ms median = 427.57ms mean = 427.73ms mean = 427.97ms
Creating MNN Interpreter: mobilevitv2_050
(index: 985,  score: 8.414091), (index: 309,  score: 2.655013), (index: 89,  score: 2.475482), 
[107 iters] min = 187.87ms max = 188.36ms median = 187.93ms mean = 188.01ms mean = 188.26ms
Creating MNN Interpreter: mobilevitv2_075
(index: 985,  score: 8.284222), (index: 309,  score: 2.720599), (index: 308,  score: 2.143365), 
[57 iters] min = 351.93ms max = 352.36ms median = 352.00ms mean = 352.08ms mean = 352.32ms
Creating MNN Interpreter: mobilevitv2_100
(index: 985,  score: 8.258598), (index: 557,  score: 2.323085), (index: 309,  score: 2.103235), 
[36 iters] min = 560.66ms max = 561.48ms median = 560.83ms mean = 560.93ms mean = 561.18ms
Creating MNN Interpreter: mobilevitv2_125
(index: 985,  score: 8.478318), (index: 309,  score: 2.083009), (index: 113,  score: 1.427779), 
[25 iters] min = 810.06ms max = 810.85ms median = 810.60ms mean = 810.41ms mean = 810.65ms
Creating MNN Interpreter: mobilevitv2_150
(index: 985,  score: 9.081230), (index: 308,  score: 2.288944), (index: 301,  score: 2.262866), 
[19 iters] min =1100.40ms max =1100.97ms median =1100.68ms mean =1100.61ms mean =1100.86ms
Creating MNN Interpreter: mobilevitv2_175
(index: 985,  score: 8.934436), (index: 494,  score: 2.101688), (index: 309,  score: 1.884150), 
[14 iters] min =1432.13ms max =1432.79ms median =1432.51ms mean =1432.52ms mean =1432.77ms
Creating MNN Interpreter: mobilevitv2_200
(index: 985,  score: 8.605928), (index: 309,  score: 2.242715), (index: 308,  score: 2.195836), 
[12 iters] min =1814.90ms max =1816.61ms median =1815.31ms mean =1815.47ms mean =1815.72ms
Creating MNN Interpreter: mobilevit_xx_small
(index: 985,  score: 12.431662), (index: 309,  score: 6.492202), (index: 308,  score: 6.248194), 
[112 iters] min = 178.23ms max = 178.69ms median = 178.41ms mean = 178.33ms mean = 178.58ms
Creating MNN Interpreter: mobilevit_x_small
(index: 985,  score: 13.044968), (index: 89,  score: 6.823716), (index: 309,  score: 5.869482), 
[52 iters] min = 388.41ms max = 389.17ms median = 388.82ms mean = 388.68ms mean = 388.93ms
Creating MNN Interpreter: mobilevit_small
(index: 985,  score: 10.440684), (index: 309,  score: 3.714748), (index: 838,  score: 3.706903), 
[34 iters] min = 603.00ms max = 604.14ms median = 603.55ms mean = 603.65ms mean = 603.89ms
Creating MNN Interpreter: LeViT_128S
(index: 985,  score: 11.709262), (index: 308,  score: 3.568025), (index: 309,  score: 3.375847), 
[214 iters] min =  93.37ms max =  93.72ms median =  93.41ms mean =  93.44ms mean =  93.63ms
Creating MNN Interpreter: LeViT_128
(index: 985,  score: 11.346603), (index: 309,  score: 3.408504), (index: 113,  score: 3.297330), 
[156 iters] min = 128.06ms max = 128.39ms median = 128.21ms mean = 128.15ms mean = 128.33ms
Creating MNN Interpreter: LeViT_192
(index: 985,  score: 11.811327), (index: 324,  score: 3.396982), (index: 326,  score: 3.303844), 
[106 iters] min = 189.21ms max = 189.71ms median = 189.25ms mean = 189.37ms mean = 189.56ms
Creating MNN Interpreter: LeViT_256
(index: 985,  score: 11.188660), (index: 108,  score: 3.035140), (index: 309,  score: 2.935835), 
[67 iters] min = 301.08ms max = 301.79ms median = 301.32ms mean = 301.31ms mean = 301.50ms
Creating MNN Interpreter: resnet50
(index: 985,  score: 7.986950), (index: 113,  score: -5.246493), (index: 310,  score: -5.445892), 
[27 iters] min = 742.98ms max = 743.90ms median = 743.41ms mean = 743.31ms mean = 743.49ms
Creating MNN Interpreter: mobilenetv3_large_100
(index: 985,  score: 9.726588), (index: 310,  score: 2.717167), (index: 308,  score: 2.388682), 
[258 iters] min =  77.38ms max =  77.72ms median =  77.46ms mean =  77.45ms mean =  77.64ms
Creating MNN Interpreter: tf_efficientnetv2_b0
(index: 985,  score: 9.735068), (index: 309,  score: 2.587826), (index: 310,  score: 2.398119), 
[107 iters] min = 188.24ms max = 188.54ms median = 188.33ms mean = 188.35ms mean = 188.54ms
Creating MNN Interpreter: tf_efficientnetv2_b1
(index: 985,  score: 9.685617), (index: 309,  score: 2.282608), (index: 310,  score: 2.219991), 
[71 iters] min = 281.45ms max = 281.88ms median = 281.53ms mean = 281.60ms mean = 281.81ms
Creating MNN Interpreter: tf_efficientnetv2_b2
(index: 985,  score: 10.032533), (index: 883,  score: 2.633862), (index: 309,  score: 2.177293), 
[49 iters] min = 410.23ms max = 411.31ms median = 410.62ms mean = 410.51ms mean = 410.77ms
Creating MNN Interpreter: tf_efficientnetv2_b3
(index: 985,  score: 9.174402), (index: 955,  score: 2.844466), (index: 310,  score: 2.219664), 
[29 iters] min = 696.18ms max = 697.27ms median = 696.18ms mean = 696.48ms mean = 696.81ms
```

### Cortex-a55

```bash
$ taskset -c 3 ./mnn_perf
Creating MNN Interpreter: efficientformerv2_s0
The device support i8sdot:1, support fp16:1, support i8mm: 0
(index: 985,  score: 11.719070), (index: 644,  score: 4.942233), (index: 309,  score: 3.837214), 
[123 iters] min = 162.16ms max = 165.05ms median = 162.40ms mean = 162.77ms mean = 162.95ms
Creating MNN Interpreter: efficientformerv2_s1
(index: 985,  score: 13.267050), (index: 984,  score: 4.345687), (index: 308,  score: 4.289116), 
[80 iters] min = 251.93ms max = 254.98ms median = 252.26ms mean = 252.69ms mean = 252.86ms
Creating MNN Interpreter: efficientformerv2_s2
(index: 985,  score: 12.623688), (index: 22,  score: 3.934839), (index: 309,  score: 3.621716), 
[45 iters] min = 447.47ms max = 451.66ms median = 448.89ms mean = 448.87ms mean = 449.05ms
Creating MNN Interpreter: SwiftFormer_XS
(index: 985,  score: 11.777540), (index: 883,  score: 4.872621), (index: 309,  score: 4.720006), 
[92 iters] min = 217.38ms max = 219.88ms median = 217.90ms mean = 217.91ms mean = 218.08ms
Creating MNN Interpreter: SwiftFormer_S
(index: 985,  score: 13.017500), (index: 720,  score: 4.264023), (index: 89,  score: 4.236666), 
[63 iters] min = 319.31ms max = 322.19ms median = 320.05ms mean = 319.94ms mean = 320.11ms
Creating MNN Interpreter: SwiftFormer_L1
(index: 985,  score: 13.600887), (index: 310,  score: 4.213078), (index: 309,  score: 4.000207), 
[41 iters] min = 487.86ms max = 492.59ms median = 488.76ms mean = 489.31ms mean = 489.49ms
Creating MNN Interpreter: EMO_1M
(index: 985,  score: 9.835707), (index: 309,  score: 4.373645), (index: 310,  score: 3.886256), 
[142 iters] min = 140.39ms max = 141.90ms median = 140.59ms mean = 140.68ms mean = 140.86ms
Creating MNN Interpreter: EMO_2M
(index: 985,  score: 9.492629), (index: 309,  score: 3.385969), (index: 308,  score: 3.221591), 
[95 iters] min = 210.34ms max = 212.22ms median = 210.62ms mean = 210.75ms mean = 210.91ms
Creating MNN Interpreter: EMO_5M
(index: 985,  score: 9.188762), (index: 883,  score: 2.813849), (index: 872,  score: 2.550485), 
[55 iters] min = 368.87ms max = 371.92ms median = 369.43ms mean = 369.64ms mean = 369.82ms
Creating MNN Interpreter: EMO_6M
(index: 985,  score: 9.295821), (index: 309,  score: 2.286871), (index: 308,  score: 2.279376), 
[51 iters] min = 393.98ms max = 397.32ms median = 394.39ms mean = 394.91ms mean = 395.11ms
Creating MNN Interpreter: edgenext_xx_small
(index: 985,  score: 10.561434), (index: 309,  score: 5.250806), (index: 310,  score: 4.911592), 
[157 iters] min = 127.16ms max = 131.19ms median = 127.88ms mean = 127.67ms mean = 127.96ms
Creating MNN Interpreter: edgenext_x_small
(index: 985,  score: 9.692822), (index: 309,  score: 4.415436), (index: 308,  score: 3.541662), 
[78 iters] min = 252.09ms max = 261.74ms median = 258.39ms mean = 257.62ms mean = 257.91ms
Creating MNN Interpreter: edgenext_small
(index: 985,  score: 12.133100), (index: 309,  score: 4.457827), (index: 308,  score: 3.973910), 
[40 iters] min = 507.36ms max = 518.22ms median = 510.86ms mean = 509.62ms mean = 509.92ms
Creating MNN Interpreter: mobilevitv2_050
(index: 985,  score: 8.414091), (index: 309,  score: 2.655013), (index: 89,  score: 2.475482), 
[99 iters] min = 202.69ms max = 204.62ms median = 203.23ms mean = 203.27ms mean = 203.57ms
Creating MNN Interpreter: mobilevitv2_075
(index: 985,  score: 8.284222), (index: 309,  score: 2.720599), (index: 308,  score: 2.143365), 
[52 iters] min = 387.97ms max = 391.15ms median = 389.03ms mean = 389.19ms mean = 389.48ms
Creating MNN Interpreter: mobilevitv2_100
(index: 985,  score: 8.258598), (index: 557,  score: 2.323085), (index: 309,  score: 2.103235), 
[32 iters] min = 634.63ms max = 639.50ms median = 635.57ms mean = 636.30ms mean = 636.58ms
Creating MNN Interpreter: mobilevitv2_125
(index: 985,  score: 8.478318), (index: 309,  score: 2.083009), (index: 113,  score: 1.427779), 
[22 iters] min = 934.69ms max = 939.86ms median = 935.06ms mean = 936.17ms mean = 936.45ms
Creating MNN Interpreter: mobilevitv2_150
(index: 985,  score: 9.081230), (index: 308,  score: 2.288944), (index: 301,  score: 2.262866), 
[16 iters] min =1278.44ms max =1285.48ms median =1278.83ms mean =1282.12ms mean =1282.43ms
Creating MNN Interpreter: mobilevitv2_175
(index: 985,  score: 8.934436), (index: 494,  score: 2.101688), (index: 309,  score: 1.884150), 
[12 iters] min =1672.45ms max =1683.81ms median =1672.45ms mean =1675.69ms mean =1675.98ms
Creating MNN Interpreter: mobilevitv2_200
(index: 985,  score: 8.605928), (index: 309,  score: 2.242715), (index: 308,  score: 2.195836), 
[10 iters] min =2113.58ms max =2118.58ms median =2117.10ms mean =2116.06ms mean =2116.38ms
Creating MNN Interpreter: mobilevit_xx_small
(index: 985,  score: 12.431662), (index: 309,  score: 6.492202), (index: 308,  score: 6.248194), 
[96 iters] min = 208.96ms max = 214.04ms median = 209.30ms mean = 209.84ms mean = 210.12ms
Creating MNN Interpreter: mobilevit_x_small
(index: 985,  score: 13.044968), (index: 89,  score: 6.823716), (index: 309,  score: 5.869482), 
[45 iters] min = 449.62ms max = 452.72ms median = 449.91ms mean = 450.36ms mean = 450.66ms
Creating MNN Interpreter: mobilevit_small
(index: 985,  score: 10.440684), (index: 309,  score: 3.714748), (index: 838,  score: 3.706903), 
[29 iters] min = 691.67ms max = 696.22ms median = 691.67ms mean = 693.24ms mean = 693.53ms
Creating MNN Interpreter: LeViT_128S
(index: 985,  score: 11.709262), (index: 308,  score: 3.568025), (index: 309,  score: 3.375847), 
[194 iters] min = 102.78ms max = 104.01ms median = 103.33ms mean = 103.09ms mean = 103.26ms
Creating MNN Interpreter: LeViT_128
(index: 985,  score: 11.346603), (index: 309,  score: 3.408504), (index: 113,  score: 3.297330), 
[142 iters] min = 140.97ms max = 142.98ms median = 141.32ms mean = 141.32ms mean = 141.50ms
Creating MNN Interpreter: LeViT_192
(index: 985,  score: 11.811327), (index: 324,  score: 3.396982), (index: 326,  score: 3.303844), 
[99 iters] min = 203.01ms max = 205.30ms median = 203.56ms mean = 203.54ms mean = 203.71ms
Creating MNN Interpreter: LeViT_256
(index: 985,  score: 11.188660), (index: 108,  score: 3.035140), (index: 309,  score: 2.935835), 
[60 iters] min = 336.15ms max = 339.64ms median = 338.88ms mean = 337.10ms mean = 337.28ms
Creating MNN Interpreter: resnet50
(index: 985,  score: 7.986950), (index: 113,  score: -5.246493), (index: 310,  score: -5.445892), 
[24 iters] min = 836.40ms max = 842.69ms median = 839.62ms mean = 838.72ms mean = 838.90ms
Creating MNN Interpreter: mobilenetv3_large_100
(index: 985,  score: 9.726588), (index: 310,  score: 2.717167), (index: 308,  score: 2.388682), 
[229 iters] min =  86.62ms max =  88.74ms median =  87.38ms mean =  87.18ms mean =  87.36ms
Creating MNN Interpreter: tf_efficientnetv2_b0
(index: 985,  score: 9.735068), (index: 309,  score: 2.587826), (index: 310,  score: 2.398119), 
[97 iters] min = 205.46ms max = 207.19ms median = 206.01ms mean = 206.01ms mean = 206.20ms
Creating MNN Interpreter: tf_efficientnetv2_b1
(index: 985,  score: 9.685617), (index: 309,  score: 2.282608), (index: 310,  score: 2.219991), 
[64 iters] min = 312.64ms max = 314.64ms median = 313.13ms mean = 313.31ms mean = 313.48ms
Creating MNN Interpreter: tf_efficientnetv2_b2
(index: 985,  score: 10.032533), (index: 883,  score: 2.633862), (index: 309,  score: 2.177293), 
[46 iters] min = 441.20ms max = 444.77ms median = 441.42ms mean = 441.90ms mean = 442.16ms
Creating MNN Interpreter: tf_efficientnetv2_b3
(index: 985,  score: 9.174402), (index: 955,  score: 2.844466), (index: 310,  score: 2.219664), 
[26 iters] min = 769.85ms max = 774.04ms median = 770.41ms mean = 771.44ms mean = 771.74ms
```

## Mail G610

- [Mali-G610](https://developer.arm.com/Processors/Mali-G610)

```bash
$ sudo dmesg | grep gpu     
[   25.487203] vdd_gpu_s0: supplied by vcc5v0_sys
[   25.489628] vdd_gpu_s0: 550 <--> 950 mV at 750 mV, enabled
[   26.996846] rockchip-pm-domain fd8d8000.power-management:power-controller: Looking up gpu-supply from device tree
[   26.996943] rockchip-pm-domain fd8d8000.power-management:power-controller: Looking up gpu-supply property in node /power-management@fd8d8000/power-controller failed
[   26.997150] mali fb000000.gpu: Kernel DDK version g18p0-01eac0
[   27.009473] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.009733] mali fb000000.gpu: Looking up mem-supply from device tree
[   27.009945] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.009988] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.009995] vdd_gpu_s0: Failed to create debugfs directory
[   27.010004] mali fb000000.gpu: Looking up mem-supply from device tree
[   27.010029] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.010035] vdd_gpu_s0: Failed to create debugfs directory
[   27.010625] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.023136] vdd_gpu_s0: could not add device link fb000000.gpu: -EEXIST
[   27.023146] vdd_gpu_s0: Failed to create debugfs directory
[   27.027307] mali fb000000.gpu: bin=0
[   27.035119] mali fb000000.gpu: leakage=15
[   27.036870] mali fb000000.gpu: Looking up mali-supply from device tree
[   27.040626] debugfs: Directory 'fb000000.gpu-mali' with parent 'vdd_gpu_s0' already present!
[   27.057876] mali fb000000.gpu: pvtm=827
[   27.069517] mali fb000000.gpu: pvtm-volt-sel=1
[   27.077197] mali fb000000.gpu: avs=0
[   27.088582] W : [File] : drivers/gpu/arm/bifrost/platform/rk/mali_kbase_config_rk.c; [Line] : 143; [Func] : kbase_platform_rk_init(); power-off-delay-ms not available.
[   27.101196] mali fb000000.gpu: r0p0 status 5 not found in HW issues table;
[   27.101202] mali fb000000.gpu: falling back to closest match: r0p0 status 0
[   27.101206] mali fb000000.gpu: Execution proceeding normally with fallback match
[   27.101212] mali fb000000.gpu: GPU identified as 0x7 arch 10.8.6 r0p0 status 0
[   27.101271] mali fb000000.gpu: No priority control manager is configured
[   27.101647] mali fb000000.gpu: No memory group manager is configured
[   27.101680] mali fb000000.gpu: Protected memory allocator not available
[   27.102614] mali fb000000.gpu: Capping CSF_FIRMWARE_TIMEOUT to CSF_FIRMWARE_PING_TIMEOUT
[   27.103186] mali fb000000.gpu: l=10000 h=85000 hyst=5000 l_limit=0 h_limit=800000000 h_table=0
[   27.106270] mali fb000000.gpu: Probed as mali0
[   27.847960] I : [File] : drivers/gpu/arm/mali400/mali/linux/mali_kernel_linux.c; [Line] : 406; [Func] : mali_module_init(); svn_rev_string_from_arm of this mali_ko is '', rk_ko_ver is '5', built at '06:00:37', on 'Aug 14 2023'.
[   49.253576] mali fb000000.gpu: Loading Mali firmware 0x1010000
[   49.257998] mali fb000000.gpu: Mali firmware git_sha: ee476db42870778306fa8d559a605a73f13e455c 
```

- first performace

```bash
$ echo $XDG_SESSION_TYPE
wayland

$ glmark2-wayland
=======================================================
    glmark2 2021.02
=======================================================
    OpenGL Information
    GL_VENDOR:     Panfrost
    GL_RENDERER:   Mali-G610 (Panfrost)
    GL_VERSION:    3.3 (Compatibility Profile) Mesa 23.0.0-devel
=======================================================
[build] use-vbo=false: FPS: 1261 FrameTime: 0.793 ms
[build] use-vbo=true: FPS: 1602 FrameTime: 0.624 ms
[texture] texture-filter=nearest: FPS: 1607 FrameTime: 0.622 ms
[texture] texture-filter=linear: FPS: 1575 FrameTime: 0.635 ms
[texture] texture-filter=mipmap: FPS: 1562 FrameTime: 0.640 ms
[shading] shading=gouraud: FPS: 1475 FrameTime: 0.678 ms
[shading] shading=blinn-phong-inf: FPS: 1441 FrameTime: 0.694 ms
[shading] shading=phong: FPS: 1364 FrameTime: 0.733 ms
[shading] shading=cel: FPS: 1374 FrameTime: 0.728 ms
[bump] bump-render=high-poly: FPS: 1025 FrameTime: 0.976 ms
[bump] bump-render=normals: FPS: 1593 FrameTime: 0.628 ms
[bump] bump-render=height: FPS: 1592 FrameTime: 0.628 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 1330 FrameTime: 0.752 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 908 FrameTime: 1.101 ms
[pulsar] light=false:quads=5:texture=false: FPS: 1336 FrameTime: 0.749 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 273 FrameTime: 3.663 ms
[desktop] effect=shadow:windows=4: FPS: 736 FrameTime: 1.359 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 194 FrameTime: 5.155 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 188 FrameTime: 5.319 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 264 FrameTime: 3.788 ms
[ideas] speed=duration: FPS: 417 FrameTime: 2.398 ms
[jellyfish] <default>: FPS: 1137 FrameTime: 0.880 ms
[terrain] <default>: FPS: 61 FrameTime: 16.393 ms
[shadow] <default>: FPS: 865 FrameTime: 1.156 ms
[refract] <default>: FPS: 332 FrameTime: 3.012 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 1543 FrameTime: 0.648 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 1327 FrameTime: 0.754 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 1311 FrameTime: 0.763 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 1297 FrameTime: 0.771 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 1279 FrameTime: 0.782 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 1309 FrameTime: 0.764 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 1313 FrameTime: 0.762 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 1298 FrameTime: 0.770 ms
=======================================================
                                  glmark2 Score: 1096 
=======================================================


$ glmark2-es2-wayland 
=======================================================
    glmark2 2021.02
=======================================================
    OpenGL Information
    GL_VENDOR:     Panfrost
    GL_RENDERER:   Mali-G610 (Panfrost)
    GL_VERSION:    OpenGL ES 3.1 Mesa 23.0.0-devel
=======================================================
[build] use-vbo=false: FPS: 1293 FrameTime: 0.773 ms
[build] use-vbo=true: FPS: 1638 FrameTime: 0.611 ms
[texture] texture-filter=nearest: FPS: 1644 FrameTime: 0.608 ms
[texture] texture-filter=linear: FPS: 1665 FrameTime: 0.601 ms
[texture] texture-filter=mipmap: FPS: 1646 FrameTime: 0.608 ms
[shading] shading=gouraud: FPS: 1513 FrameTime: 0.661 ms
[shading] shading=blinn-phong-inf: FPS: 1491 FrameTime: 0.671 ms
[shading] shading=phong: FPS: 1412 FrameTime: 0.708 ms
[shading] shading=cel: FPS: 1420 FrameTime: 0.704 ms
[bump] bump-render=high-poly: FPS: 1070 FrameTime: 0.935 ms
[bump] bump-render=normals: FPS: 1651 FrameTime: 0.606 ms
[bump] bump-render=height: FPS: 1646 FrameTime: 0.608 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 1488 FrameTime: 0.672 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 1189 FrameTime: 0.841 ms
[pulsar] light=false:quads=5:texture=false: FPS: 1531 FrameTime: 0.653 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 280 FrameTime: 3.571 ms
[desktop] effect=shadow:windows=4: FPS: 752 FrameTime: 1.330 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 194 FrameTime: 5.155 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 179 FrameTime: 5.587 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 269 FrameTime: 3.717 ms
[ideas] speed=duration: FPS: 423 FrameTime: 2.364 ms
[jellyfish] <default>: FPS: 1119 FrameTime: 0.894 ms
[terrain] <default>: FPS: 60 FrameTime: 16.667 ms
[shadow] <default>: FPS: 880 FrameTime: 1.136 ms
[refract] <default>: FPS: 333 FrameTime: 3.003 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 1563 FrameTime: 0.640 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 1502 FrameTime: 0.666 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 1563 FrameTime: 0.640 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 1556 FrameTime: 0.643 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 1520 FrameTime: 0.658 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 1564 FrameTime: 0.639 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 1557 FrameTime: 0.642 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 1523 FrameTime: 0.657 ms
=======================================================
                                  glmark2 Score: 1185 
=======================================================
```

### vulkan?

- [Vulkan not working in Mali-G610](https://gitlab.freedesktop.org/panfrost/mesa/-/issues/17)
- [Vulcan for Panfrost](https://www.reddit.com/r/OrangePI/comments/15667ng/vulcan_for_panfrost/)
- [A helping Arm for Panfrost](https://www.collabora.com/news-and-blog/news-and-events/a-helping-arm-for-panfrost.html)

### opencl

```bash
$ apt search g610              
Sorting... Done
Full Text Search... Done
libmali-g610-x11/jammy,now 1.0.5-2 arm64
  This is libmali g610 x11 blobs

mali-g610-firmware/jammy,now 1.0.2 all [installed]
  <insert up to 60 chars description>
$ sudo apt install libmali-g610-x11
```

- performance

```log
$ cat /etc/OpenCL/vendors/mali-arm64.icd
/usr/lib/aarch64-linux-gnu/libmali-x11/libmali-valhall-g610-g13p0-x11-wayland-gbm.so
Creating MNN Interpreter: resnet50
The device support i8sdot:1, support fp16:1, support i8mm: 0
arm_release_ver: g13p0-01eac0, rk_so_ver: 3
(index: 985,  score: 7.988281), (index: 113,  score: -5.160156), (index: 307,  score: -5.410156), 
[440 iters] min =   1.34ms max =   2.69ms median =   1.84ms mean =   1.84ms mean =  45.48ms
Creating MNN Interpreter: mobilenetv3_large_100
(index: 985,  score: 9.687500), (index: 310,  score: 2.724609), (index: 308,  score: 2.384766), 
[1198 iters] min =  14.69ms max =  15.45ms median =  14.94ms mean =  14.96ms mean =  16.70ms
Creating MNN Interpreter: tf_efficientnetv2_b0
(index: 985,  score: 9.703125), (index: 309,  score: 2.578125), (index: 310,  score: 2.404297), 
[596 iters] min =  31.37ms max =  39.88ms median =  31.75ms mean =  31.94ms mean =  33.56ms
Creating MNN Interpreter: tf_efficientnetv2_b1
(index: 985,  score: 9.671875), (index: 309,  score: 2.289062), (index: 310,  score: 2.210938), 
[397 iters] min =  47.88ms max =  59.14ms median =  48.61ms mean =  48.71ms mean =  50.43ms
Creating MNN Interpreter: tf_efficientnetv2_b2
(index: 985,  score: 10.054688), (index: 883,  score: 2.615234), (index: 309,  score: 2.158203), 
[296 iters] min =  64.33ms max =  66.63ms median =  65.63ms mean =  65.61ms mean =  67.68ms
Creating MNN Interpreter: tf_efficientnetv2_b3
(index: 985,  score: 9.234375), (index: 955,  score: 2.845703), (index: 310,  score: 2.205078), 
[194 iters] min =  89.87ms max = 102.16ms median = 100.75ms mean = 100.94ms mean = 103.50ms
-------

$ cat /etc/OpenCL/vendors/mali-arm64.icd
/home/albert/work/opengl/libmali-valhall-g610-g15p0-wayland.so
Creating MNN Interpreter: resnet50
The device support i8sdot:1, support fp16:1, support i8mm: 0
arm_release_ver of this libmali is 'g6p0-01eac0', rk_so_ver is '6'.
(index: 985,  score: 7.988281), (index: 113,  score: -5.160156), (index: 307,  score: -5.410156), 
[437 iters] min =   1.39ms max =   2.77ms median =   1.96ms mean =   1.95ms mean =  45.81ms
Creating MNN Interpreter: mobilenetv3_large_100
(index: 985,  score: 9.687500), (index: 310,  score: 2.724609), (index: 308,  score: 2.384766), 
[1034 iters] min =  15.47ms max =  38.45ms median =  17.64ms mean =  17.70ms mean =  19.36ms
Creating MNN Interpreter: tf_efficientnetv2_b0
(index: 985,  score: 9.703125), (index: 309,  score: 2.578125), (index: 310,  score: 2.404297), 
[565 iters] min =  32.85ms max =  35.53ms median =  33.59ms mean =  33.66ms mean =  35.40ms
Creating MNN Interpreter: tf_efficientnetv2_b1
(index: 985,  score: 9.671875), (index: 309,  score: 2.289062), (index: 310,  score: 2.210938), 
[399 iters] min =  44.94ms max =  62.52ms median =  50.67ms mean =  48.44ms mean =  50.20ms
Creating MNN Interpreter: tf_efficientnetv2_b2
(index: 985,  score: 10.054688), (index: 883,  score: 2.615234), (index: 309,  score: 2.158203), 
[315 iters] min =  59.29ms max =  67.59ms median =  60.98ms mean =  61.48ms mean =  63.55ms
Creating MNN Interpreter: tf_efficientnetv2_b3
(index: 985,  score: 9.234375), (index: 955,  score: 2.845703), (index: 310,  score: 2.205078), 
[209 iters] min =  91.51ms max = 102.64ms median =  94.30ms mean =  93.60ms mean =  96.14ms
```

## khadas linux image version

- [OS images collection for online installation](https://dl.khadas.com/.images/edge2/) via [oowow-wizard](https://docs.khadas.com/software/oowow/getting-started#oowow-wizard)
- https://dl.khadas.com/.images/edge2/edge2-ubuntu-22.04-gnome-linux-5.10-fenix-1.5-230425.img.xz
- [Khadas Edge2 Pro review – A Rockchip RK3588S SBC tested with Ubuntu 22.04](https://www.cnx-software.com/2022/09/20/khadas-edge2-pro-review-rockchip-rk3588s-sbc-ubuntu-22-04/)

### GPU

- first glance

```bash
$ eglinfo
EGL client extensions string:
    EGL_EXT_client_extensions EGL_EXT_platform_base
    EGL_KHR_client_get_all_proc_addresses EGL_KHR_platform_gbm
    EGL_KHR_platform_wayland EGL_EXT_platform_wayland

GBM platform:
arm_release_ver of this libmali is 'g6p0-01eac0', rk_so_ver is '6'.
eglinfo: eglInitialize failed

Wayland platform:
EGL API version: 1.4
EGL vendor string: ARM
EGL version string: 1.4 Valhall-"g6p0-01eac0"
EGL client APIs: OpenGL_ES
EGL extensions string:
    EGL_WL_bind_wayland_display EGL_NV_context_priority_realtime
    EGL_KHR_partial_update EGL_EXT_swap_buffers_with_damage
    EGL_KHR_swap_buffers_with_damage EGL_KHR_config_attribs EGL_KHR_image
    EGL_KHR_image_base EGL_KHR_fence_sync EGL_KHR_wait_sync
    EGL_KHR_gl_colorspace EGL_KHR_get_all_proc_addresses
    EGL_IMG_context_priority EGL_KHR_no_config_context
    EGL_EXT_image_dma_buf_import EGL_EXT_image_dma_buf_import_modifiers
    EGL_EXT_yuv_surface EGL_EXT_pixel_format_float
    EGL_ARM_pixmap_multisample_discard EGL_KHR_gl_texture_2D_image
    EGL_KHR_gl_renderbuffer_image EGL_KHR_create_context
    EGL_KHR_surfaceless_context EGL_KHR_gl_texture_cubemap_image
    EGL_EXT_image_gl_colorspace EGL_EXT_create_context_robustness
Configurations:
     bf lv colorbuffer dp st  ms    vis   cav bi  renderable  supported
  id sz  l  r  g  b  a th cl ns b    id   eat nd gl es es2 vg surfaces 
---------------------------------------------------------------------
0x01 32  0  8  8  8  8  0  0  0 0 0x00--      a     y  y     win,pb
0x02 32  0  8  8  8  8 24  0  0 0 0x00--      a     y  y     win,pb
0x03 32  0  8  8  8  8 24  8  0 0 0x00--      a     y  y     win,pb
0x04 32  0  8  8  8  8 24  8  4 1 0x00--      a     y  y     win,pb
0x05 16  0  5  6  5  0  0  0  0 0 0x00--      y     y  y     win,pb
0x06 16  0  5  6  5  0 24  0  0 0 0x00--      y     y  y     win,pb
0x07 16  0  5  6  5  0 24  8  0 0 0x00--      y     y  y     win,pb
0x08 16  0  5  6  5  0 24  8  4 1 0x00--      y     y  y     win,pb
0x09 24  0  8  8  8  0  0  0  0 0 0x00--      y     y  y     win,pb
0x0a 24  0  8  8  8  0 24  8  0 0 0x00--      y     y  y     win,pb
0x0b 24  0  8  8  8  0  0  0  4 1 0x00--      y     y  y     win,pb
0x0c 24  0  8  8  8  0 24  8  4 1 0x00--      y     y  y     win,pb
0x0d 16  0  5  5  5  1 24  8  0 0 0x00--      a     y  y     win,pb
0x0e 16  0  5  5  5  1 24  8  4 1 0x00--      a     y  y     win,pb
0x0f 16  0  4  4  4  4 24  8  0 0 0x00--      a     y  y     win,pb
0x10 16  0  4  4  4  4 24  8  4 1 0x00--      a     y  y     win,pb
0x11 32  0  8  8  8  8 24  8  8 1 0x00--      a     y  y     win,pb
0x12 16  0  5  6  5  0 24  8  8 1 0x00--      y     y  y     win,pb
0x13 24  0  8  8  8  0 24  8  8 1 0x00--      y     y  y     win,pb
0x14 32  0  8  8  8  8 24  8 16 1 0x00--      a     y  y     win,pb
0x15 16  0  5  6  5  0 24  8 16 1 0x00--      y     y  y     win,pb
0x16 24  0  8  8  8  0 24  8 16 1 0x00--      y     y  y     win,pb
0x17 24  0  8  8  8  0  0  0  0 0 0x00--            y  y     pb
0x18 64  0 16 16 16 16 24  8  0 0 0x00--            y  y     pb
0x19 32  0 10 10 10  2 24  8  0 0 0x00--      a     y  y     pb
0x1a 24  0  8  8  8  0  0  0  0 0 0x00--      y     y  y     win,pb

$ glmark2-es2-wayland 
arm_release_ver of this libmali is 'g6p0-01eac0', rk_so_ver is '6'.
arm_release_ver of this libmali is 'g6p0-01eac0', rk_so_ver is '6'.
=======================================================
    glmark2 2021.02
=======================================================
    OpenGL Information
    GL_VENDOR:     ARM
    GL_RENDERER:   Mali-LODX
    GL_VERSION:    OpenGL ES 3.2 v1.g6p0-01eac0.ba52c908d926792b8f5fe28f383a2b03
=======================================================
[build] use-vbo=false: FPS: 2872 FrameTime: 0.348 ms
[build] use-vbo=true: FPS: 3909 FrameTime: 0.256 ms
[texture] texture-filter=nearest: FPS: 4280 FrameTime: 0.234 ms
[texture] texture-filter=linear: FPS: 4385 FrameTime: 0.228 ms
[texture] texture-filter=mipmap: FPS: 4379 FrameTime: 0.228 ms
[shading] shading=gouraud: FPS: 3516 FrameTime: 0.284 ms
[shading] shading=blinn-phong-inf: FPS: 3310 FrameTime: 0.302 ms
[shading] shading=phong: FPS: 3268 FrameTime: 0.306 ms
[shading] shading=cel: FPS: 3819 FrameTime: 0.262 ms
[bump] bump-render=high-poly: FPS: 2376 FrameTime: 0.421 ms
[bump] bump-render=normals: FPS: 5207 FrameTime: 0.192 ms
[bump] bump-render=height: FPS: 5019 FrameTime: 0.199 ms
[effect2d] kernel=0,1,0;1,-4,1;0,1,0;: FPS: 4609 FrameTime: 0.217 ms
[effect2d] kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;: FPS: 2958 FrameTime: 0.338 ms
[pulsar] light=false:quads=5:texture=false: FPS: 4689 FrameTime: 0.213 ms
[desktop] blur-radius=5:effect=blur:passes=1:separable=true:windows=4: FPS: 1535 FrameTime: 0.651 ms
[desktop] effect=shadow:windows=4: FPS: 2799 FrameTime: 0.357 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 480 FrameTime: 2.083 ms
[buffer] columns=200:interleave=false:update-dispersion=0.9:update-fraction=0.5:update-method=subdata: FPS: 254 FrameTime: 3.937 ms
[buffer] columns=200:interleave=true:update-dispersion=0.9:update-fraction=0.5:update-method=map: FPS: 783 FrameTime: 1.277 ms
[ideas] speed=duration: FPS: 2187 FrameTime: 0.457 ms
[jellyfish] <default>: FPS: 3038 FrameTime: 0.329 ms
[terrain] <default>: FPS: 296 FrameTime: 3.378 ms
[shadow] <default>: FPS: 2961 FrameTime: 0.338 ms
[refract] <default>: FPS: 603 FrameTime: 1.658 ms
[conditionals] fragment-steps=0:vertex-steps=0: FPS: 4445 FrameTime: 0.225 ms
[conditionals] fragment-steps=5:vertex-steps=0: FPS: 4050 FrameTime: 0.247 ms
[conditionals] fragment-steps=0:vertex-steps=5: FPS: 4458 FrameTime: 0.224 ms
[function] fragment-complexity=low:fragment-steps=5: FPS: 4405 FrameTime: 0.227 ms
[function] fragment-complexity=medium:fragment-steps=5: FPS: 4220 FrameTime: 0.237 ms
[loop] fragment-loop=false:fragment-steps=5:vertex-steps=5: FPS: 4102 FrameTime: 0.244 ms
[loop] fragment-steps=5:fragment-uniform=false:vertex-steps=5: FPS: 4097 FrameTime: 0.244 ms
[loop] fragment-steps=5:fragment-uniform=true:vertex-steps=5: FPS: 3868 FrameTime: 0.259 ms
=======================================================
                                  glmark2 Score: 3247 
=======================================================
```


# MISC

