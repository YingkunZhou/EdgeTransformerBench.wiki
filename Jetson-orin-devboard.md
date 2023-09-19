# ncnn

<details>
<summary>cortex-A78 @ 1 thread @ 2.2GHz </summary>

```log
$ MODEL=ALL make run-ncnn-perf
LD_LIBRARY_PATH=/home/loongson/work/EdgeTransformerPerf/.libs/ncnn/install/lib bin/ncnn-perf --only-test ALL --backend z
INFO: Using CPU backend
INFO: Using num_threads == 1
Creating ncnn net: efficientformerv2_s0
(index: 985,  score: 11.781250), (index: 644,  score: 4.968750), (index: 309,  score: 4.000000), 
[191 iters] min = 103.84ms max = 108.92ms median = 105.07ms mean = 105.20ms
Creating ncnn net: efficientformerv2_s1
(index: 985,  score: 13.187500), (index: 308,  score: 4.398438), (index: 984,  score: 4.390625), 
[128 iters] min = 155.03ms max = 166.47ms median = 156.28ms mean = 156.43ms
Creating ncnn net: efficientformerv2_s2
(index: 985,  score: 12.609375), (index: 22,  score: 3.921875), (index: 80,  score: 3.523438), 
[82 iters] min = 244.02ms max = 246.07ms median = 245.13ms mean = 245.11ms
SwiftFormer_XS model doesn't exist!!!
SwiftFormer_S model doesn't exist!!!
SwiftFormer_L1 model doesn't exist!!!
EMO_1M model doesn't exist!!!
EMO_2M model doesn't exist!!!
EMO_5M model doesn't exist!!!
EMO_6M model doesn't exist!!!
edgenext_xx_small model doesn't exist!!!
edgenext_x_small model doesn't exist!!!
edgenext_small model doesn't exist!!!
Creating ncnn net: mobilevitv2_050
(index: 985,  score: 8.421875), (index: 309,  score: 2.664062), (index: 89,  score: 2.494141), 
[693 iters] min =  28.63ms max =  29.16ms median =  28.89ms mean =  28.89ms
Creating ncnn net: mobilevitv2_075
(index: 985,  score: 8.257812), (index: 309,  score: 2.691406), (index: 308,  score: 2.125000), 
[376 iters] min =  52.91ms max =  53.69ms median =  53.26ms mean =  53.27ms
Creating ncnn net: mobilevitv2_100
(index: 985,  score: 8.242188), (index: 557,  score: 2.316406), (index: 309,  score: 2.091797), 
[237 iters] min =  83.81ms max =  85.10ms median =  84.46ms mean =  84.46ms
Creating ncnn net: mobilevitv2_125
(index: 985,  score: 8.453125), (index: 309,  score: 2.076172), (index: 113,  score: 1.410156), 
[165 iters] min = 119.43ms max = 122.06ms median = 121.65ms mean = 121.65ms
Creating ncnn net: mobilevitv2_150
(index: 985,  score: 9.007812), (index: 308,  score: 2.257812), (index: 301,  score: 2.234375), 
[121 iters] min = 164.76ms max = 175.67ms median = 165.74ms mean = 165.91ms
Creating ncnn net: mobilevitv2_175
(index: 985,  score: 8.882812), (index: 494,  score: 2.082031), (index: 309,  score: 1.867188), 
[93 iters] min = 211.94ms max = 217.23ms median = 216.52ms mean = 216.45ms
Creating ncnn net: mobilevitv2_200
(index: 985,  score: 8.554688), (index: 309,  score: 2.222656), (index: 308,  score: 2.183594), 
[73 iters] min = 272.63ms max = 284.75ms median = 273.60ms mean = 274.62ms
Creating ncnn net: mobilevit_xx_small
(index: 999,  score: -nan), (index: 998,  score: -nan), (index: 997,  score: -nan), 
[1461 iters] min =  13.56ms max =  14.00ms median =  13.69ms mean =  13.69ms
mobilevit_x_small model doesn't exist!!!
mobilevit_small model doesn't exist!!!
LeViT_128S model doesn't exist!!!
LeViT_128 model doesn't exist!!!
LeViT_192 model doesn't exist!!!
LeViT_256 model doesn't exist!!!
Creating ncnn net: resnet50
(index: 985,  score: 7.875000), (index: 113,  score: -5.207031), (index: 307,  score: -5.398438), 
[193 iters] min =  99.34ms max = 104.74ms median = 104.15ms mean = 104.14ms
Creating ncnn net: mobilenetv3_large_100
(index: 985,  score: 9.726562), (index: 310,  score: 2.718750), (index: 308,  score: 2.394531), 
[1541 iters] min =  12.87ms max =  13.25ms median =  12.98ms mean =  12.99ms
Creating ncnn net: tf_efficientnetv2_b0
(index: 985,  score: 9.734375), (index: 309,  score: 2.583984), (index: 310,  score: 2.402344), 
[617 iters] min =  31.53ms max =  32.65ms median =  32.45ms mean =  32.45ms
Creating ncnn net: tf_efficientnetv2_b1
(index: 985,  score: 9.687500), (index: 309,  score: 2.289062), (index: 310,  score: 2.222656), 
[418 iters] min =  47.47ms max =  48.20ms median =  47.84ms mean =  47.85ms
Creating ncnn net: tf_efficientnetv2_b2
(index: 985,  score: 10.023438), (index: 883,  score: 2.632812), (index: 309,  score: 2.167969), 
[293 iters] min =  68.14ms max =  68.78ms median =  68.42ms mean =  68.43ms
Creating ncnn net: tf_efficientnetv2_b3
(index: 985,  score: 9.210938), (index: 955,  score: 2.845703), (index: 310,  score: 2.222656), 
[171 iters] min = 116.51ms max = 117.56ms median = 117.13ms mean = 117.15ms
```
</details>