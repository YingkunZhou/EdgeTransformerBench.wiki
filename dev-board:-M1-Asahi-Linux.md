
# pytorch

<details>
<summary>M1 firestorm @ 1 thread @ 3.0GHz trace w/ onednn+acl</summary>

```bash
$ OMP_NUM_THREADS=1 MODEL=ALL make run-torch-perf 
INFO: Using num_threads == 1
INFO: Using trace CPU backend
Creating pytorch module: efficientformerv2_s0
(index: 985,  score: 11.767033), (index: 644,  score: 4.848289), (index: 108,  score: 3.925720), 
[259 iters] min =  77.08ms max =  77.55ms median =  77.28ms mean =  77.27ms
Creating pytorch module: efficientformerv2_s1
(index: 985,  score: 13.112442), (index: 89,  score: 4.162664), (index: 984,  score: 4.077511), 
[173 iters] min = 115.70ms max = 116.05ms median = 115.90ms mean = 115.89ms
Creating pytorch module: efficientformerv2_s2
(index: 985,  score: 12.485486), (index: 22,  score: 3.693231), (index: 309,  score: 3.692009), 
[110 iters] min = 183.21ms max = 183.87ms median = 183.44ms mean = 183.44ms
Creating pytorch module: SwiftFormer_XS
(index: 985,  score: 11.914165), (index: 883,  score: 5.001728), (index: 310,  score: 4.622917), 
[302 iters] min =  66.11ms max =  66.60ms median =  66.36ms mean =  66.35ms
Creating pytorch module: SwiftFormer_S
(index: 985,  score: 12.528474), (index: 89,  score: 4.334189), (index: 720,  score: 4.178121), 
[225 iters] min =  88.79ms max =  89.29ms median =  89.03ms mean =  89.03ms
Creating pytorch module: SwiftFormer_L1
(index: 985,  score: 13.233633), (index: 309,  score: 3.921279), (index: 310,  score: 3.807570), 
[159 iters] min = 126.16ms max = 126.72ms median = 126.44ms mean = 126.42ms
Creating pytorch module: EMO_1M
(index: 985,  score: 10.011185), (index: 309,  score: 4.270287), (index: 310,  score: 3.913450), 
[425 iters] min =  47.01ms max =  47.21ms median =  47.07ms mean =  47.08ms
Creating pytorch module: EMO_2M
(index: 985,  score: 9.367957), (index: 309,  score: 3.259868), (index: 308,  score: 3.008149), 
[295 iters] min =  67.80ms max =  67.97ms median =  67.87ms mean =  67.88ms
Creating pytorch module: EMO_5M
(index: 985,  score: 9.141463), (index: 883,  score: 2.990551), (index: 308,  score: 2.454388), 
[184 iters] min = 109.11ms max = 109.46ms median = 109.28ms mean = 109.27ms
Creating pytorch module: EMO_6M
(index: 985,  score: 9.396775), (index: 883,  score: 2.240934), (index: 309,  score: 2.083860), 
[171 iters] min = 117.01ms max = 117.29ms median = 117.16ms mean = 117.16ms
Creating pytorch module: edgenext_xx_small
(index: 985,  score: 10.885459), (index: 309,  score: 4.954109), (index: 310,  score: 4.638605), 
[457 iters] min =  43.71ms max =  44.01ms median =  43.83ms mean =  43.84ms
Creating pytorch module: edgenext_x_small
(index: 985,  score: 9.799909), (index: 309,  score: 4.595184), (index: 308,  score: 3.817010), 
[237 iters] min =  84.26ms max =  84.90ms median =  84.58ms mean =  84.58ms
Creating pytorch module: edgenext_small
(index: 985,  score: 12.156299), (index: 309,  score: 4.532576), (index: 308,  score: 4.049803), 
[143 iters] min = 139.58ms max = 140.45ms median = 139.87ms mean = 139.90ms
Creating pytorch module: mobilevitv2_050
(index: 985,  score: 8.315772), (index: 309,  score: 2.612400), (index: 584,  score: 2.352643), 
[508 iters] min =  39.31ms max =  39.51ms median =  39.43ms mean =  39.42ms
Creating pytorch module: mobilevitv2_075
(index: 985,  score: 8.129788), (index: 309,  score: 2.389378), (index: 308,  score: 1.880310), 
[301 iters] min =  65.51ms max =  67.36ms median =  66.55ms mean =  66.51ms
Creating pytorch module: mobilevitv2_100
(index: 985,  score: 8.256273), (index: 557,  score: 2.220434), (index: 309,  score: 1.944912), 
[206 iters] min =  96.50ms max =  98.96ms median =  96.79ms mean =  97.34ms
Creating pytorch module: mobilevitv2_125
(index: 985,  score: 8.281982), (index: 309,  score: 1.962245), (index: 883,  score: 1.285464), 
[148 iters] min = 134.15ms max = 137.07ms median = 135.35ms mean = 135.51ms
Creating pytorch module: mobilevitv2_150
(index: 985,  score: 9.098927), (index: 308,  score: 2.259606), (index: 301,  score: 2.159039), 
[113 iters] min = 176.65ms max = 179.01ms median = 177.60ms mean = 177.64ms
Creating pytorch module: mobilevitv2_175
(index: 985,  score: 8.888678), (index: 494,  score: 2.104781), (index: 309,  score: 1.869408), 
[90 iters] min = 221.84ms max = 225.91ms median = 224.27ms mean = 224.02ms
Creating pytorch module: mobilevitv2_200
(index: 985,  score: 8.531363), (index: 883,  score: 2.248764), (index: 309,  score: 2.237853), 
[73 iters] min = 274.54ms max = 278.95ms median = 277.25ms mean = 277.15ms
Creating pytorch module: mobilevit_xx_small
(index: 985,  score: 12.652477), (index: 309,  score: 6.357602), (index: 308,  score: 6.236127), 
[483 iters] min =  41.33ms max =  41.56ms median =  41.42ms mean =  41.43ms
Creating pytorch module: mobilevit_x_small
(index: 985,  score: 12.998842), (index: 89,  score: 6.411968), (index: 308,  score: 5.775460), 
[223 iters] min =  89.92ms max =  90.22ms median =  90.07ms mean =  90.07ms
Creating pytorch module: mobilevit_small
(index: 985,  score: 10.661425), (index: 838,  score: 4.319453), (index: 309,  score: 4.076357), 
[158 iters] min = 126.86ms max = 127.35ms median = 127.02ms mean = 127.04ms
Creating pytorch module: LeViT_128S
(index: 985,  score: 11.427817), (index: 308,  score: 3.451130), (index: 309,  score: 3.319760), 
[1202 iters] min =  16.61ms max =  16.70ms median =  16.65ms mean =  16.65ms
Creating pytorch module: LeViT_128
(index: 985,  score: 11.089767), (index: 309,  score: 3.409031), (index: 113,  score: 3.385418), 
[931 iters] min =  21.43ms max =  21.57ms median =  21.50ms mean =  21.50ms
Creating pytorch module: LeViT_192
(index: 985,  score: 11.594851), (index: 308,  score: 3.186359), (index: 644,  score: 3.177923), 
[732 iters] min =  27.24ms max =  27.43ms median =  27.33ms mean =  27.33ms
Creating pytorch module: LeViT_256
(index: 985,  score: 11.363824), (index: 108,  score: 3.341188), (index: 310,  score: 2.929487), 
[430 iters] min =  46.43ms max =  46.67ms median =  46.52ms mean =  46.53ms
Creating pytorch module: resnet50
(index: 985,  score: 7.495995), (index: 113,  score: -4.947914), (index: 310,  score: -5.267949), 
[104 iters] min = 192.32ms max = 195.93ms median = 193.38ms mean = 193.51ms
Creating pytorch module: mobilenetv3_large_100
(index: 985,  score: 9.592707), (index: 308,  score: 2.354278), (index: 310,  score: 2.337049), 
[688 iters] min =  28.99ms max =  29.14ms median =  29.07ms mean =  29.07ms
Creating pytorch module: tf_efficientnetv2_b0
(index: 985,  score: 9.554752), (index: 309,  score: 2.378345), (index: 108,  score: 2.289131), 
[423 iters] min =  47.25ms max =  47.45ms median =  47.35ms mean =  47.35ms
Creating pytorch module: tf_efficientnetv2_b1
(index: 985,  score: 9.484587), (index: 861,  score: 2.258526), (index: 309,  score: 2.134490), 
[286 iters] min =  69.83ms max =  70.18ms median =  70.02ms mean =  70.02ms
Creating pytorch module: tf_efficientnetv2_b2
(index: 985,  score: 9.816826), (index: 883,  score: 2.518669), (index: 113,  score: 2.046141), 
[208 iters] min =  96.39ms max =  96.84ms median =  96.57ms mean =  96.57ms
Creating pytorch module: tf_efficientnetv2_b3
(index: 985,  score: 9.089396), (index: 955,  score: 2.892824), (index: 947,  score: 2.188146), 
[127 iters] min = 158.14ms max = 158.71ms median = 158.47ms mean = 158.46ms
```
</details>

<details>
<summary>M1 firestorm @ 1 thread @ 3.0GHz mobile w/ onednn+acl</summary>

```bash
$ OMP_NUM_THREADS=1 BACK=c MODEL=ALL make run-torch-perf
LD_LIBRARY_PATH=/home/loongson/zhouyingkun/torch-acl/lib:/home/loongson/zhouyingkun/arm_compute-v23.05-bin-linux-arm64-v8.2-a-neon/lib/arm64-v8.2-a-neon:/home/loongson/zhouyingkun/opencv/lib bin/torch-perf --only-test ALL --backend c
INFO: Using num_threads == 1
INFO: Using mobile CPU backend
Creating pytorch module: efficientformerv2_s0
(index: 985,  score: 11.767030), (index: 644,  score: 4.848297), (index: 108,  score: 3.925721), 
[318 iters] min =  62.79ms max =  63.43ms median =  63.00ms mean =  63.01ms
Creating pytorch module: efficientformerv2_s1
(index: 985,  score: 13.112427), (index: 89,  score: 4.162661), (index: 984,  score: 4.077535), 
[215 iters] min =  93.15ms max =  93.60ms median =  93.37ms mean =  93.38ms
Creating pytorch module: efficientformerv2_s2
(index: 985,  score: 12.485474), (index: 22,  score: 3.693241), (index: 309,  score: 3.691998), 
[134 iters] min = 149.02ms max = 149.66ms median = 149.33ms mean = 149.33ms
Creating pytorch module: SwiftFormer_XS
(index: 985,  score: 11.914167), (index: 883,  score: 5.001735), (index: 310,  score: 4.622921), 
[314 iters] min =  63.39ms max =  64.18ms median =  63.71ms mean =  63.71ms
Creating pytorch module: SwiftFormer_S
(index: 985,  score: 12.528477), (index: 89,  score: 4.334185), (index: 720,  score: 4.178122), 
[232 iters] min =  86.12ms max =  86.98ms median =  86.42ms mean =  86.43ms
Creating pytorch module: SwiftFormer_L1
(index: 985,  score: 13.233639), (index: 309,  score: 3.921288), (index: 310,  score: 3.807554), 
[163 iters] min = 122.60ms max = 123.64ms median = 123.05ms mean = 123.04ms
EMO_1M model doesn't exist!!!
EMO_2M model doesn't exist!!!
EMO_5M model doesn't exist!!!
EMO_6M model doesn't exist!!!
Creating pytorch module: edgenext_xx_small
(index: 985,  score: 10.885463), (index: 309,  score: 4.954110), (index: 310,  score: 4.638607), 
[550 iters] min =  36.29ms max =  36.70ms median =  36.40ms mean =  36.41ms
Creating pytorch module: edgenext_x_small
(index: 985,  score: 9.799910), (index: 309,  score: 4.595183), (index: 308,  score: 3.817009), 
[279 iters] min =  71.45ms max =  72.34ms median =  71.85ms mean =  71.83ms
Creating pytorch module: edgenext_small
(index: 985,  score: 12.156300), (index: 309,  score: 4.532576), (index: 308,  score: 4.049804), 
[162 iters] min = 123.72ms max = 124.86ms median = 124.17ms mean = 124.19ms
mobilevitv2_050 model doesn't exist!!!
mobilevitv2_075 model doesn't exist!!!
mobilevitv2_100 model doesn't exist!!!
mobilevitv2_125 model doesn't exist!!!
mobilevitv2_150 model doesn't exist!!!
mobilevitv2_175 model doesn't exist!!!
mobilevitv2_200 model doesn't exist!!!
mobilevit_xx_small model doesn't exist!!!
mobilevit_x_small model doesn't exist!!!
mobilevit_small model doesn't exist!!!
Creating pytorch module: LeViT_128S
(index: 985,  score: 11.427816), (index: 308,  score: 3.451128), (index: 309,  score: 3.319762), 
[1506 iters] min =  13.26ms max =  13.32ms median =  13.29ms mean =  13.29ms
Creating pytorch module: LeViT_128
(index: 985,  score: 11.089766), (index: 309,  score: 3.409033), (index: 113,  score: 3.385415), 
[1105 iters] min =  18.08ms max =  18.14ms median =  18.10ms mean =  18.10ms
Creating pytorch module: LeViT_192
(index: 985,  score: 11.594851), (index: 308,  score: 3.186354), (index: 644,  score: 3.177923), 
[818 iters] min =  24.44ms max =  24.51ms median =  24.47ms mean =  24.47ms
Creating pytorch module: LeViT_256
(index: 985,  score: 11.363821), (index: 108,  score: 3.341193), (index: 310,  score: 2.929493), 
[496 iters] min =  40.30ms max =  40.44ms median =  40.34ms mean =  40.34ms
resnet50 model doesn't exist!!!
Creating pytorch module: mobilenetv3_large_100
(index: 985,  score: 9.592701), (index: 308,  score: 2.354276), (index: 310,  score: 2.337050), 
[1434 iters] min =  13.93ms max =  14.01ms median =  13.95ms mean =  13.96ms
Creating pytorch module: tf_efficientnetv2_b0
(index: 985,  score: 9.554751), (index: 309,  score: 2.378344), (index: 108,  score: 2.289130), 
[561 iters] min =  35.64ms max =  35.81ms median =  35.68ms mean =  35.69ms
Creating pytorch module: tf_efficientnetv2_b1
(index: 985,  score: 9.484585), (index: 861,  score: 2.258525), (index: 309,  score: 2.134489), 
[351 iters] min =  56.97ms max =  57.12ms median =  57.01ms mean =  57.02ms
Creating pytorch module: tf_efficientnetv2_b2
(index: 985,  score: 9.816826), (index: 883,  score: 2.518668), (index: 113,  score: 2.046140), 
[256 iters] min =  78.21ms max =  78.52ms median =  78.35ms mean =  78.35ms
Creating pytorch module: tf_efficientnetv2_b3
(index: 985,  score: 9.089395), (index: 955,  score: 2.892825), (index: 947,  score: 2.188146), 
[151 iters] min = 132.57ms max = 132.95ms median = 132.72ms mean = 132.74ms
```
</details>

<details>
<summary>M1 firestorm @ 1 thread @ 3.0GHz trace w/ openblas</summary>

```bash
$ OMP_NUM_THREADS=1 MODEL=ALL make run-torch-perf      
INFO: Using num_threads == 1
INFO: Using trace CPU backend
Creating pytorch module: efficientformerv2_s0
(index: 985,  score: 11.767040), (index: 644,  score: 4.848301), (index: 108,  score: 3.925720), 
[348 iters] min =  57.53ms max =  57.71ms median =  57.61ms mean =  57.61ms
Creating pytorch module: efficientformerv2_s1
(index: 985,  score: 13.112434), (index: 89,  score: 4.162667), (index: 984,  score: 4.077518), 
[234 iters] min =  85.47ms max =  85.81ms median =  85.63ms mean =  85.63ms
Creating pytorch module: efficientformerv2_s2
(index: 985,  score: 12.485489), (index: 22,  score: 3.693230), (index: 309,  score: 3.692008), 
[139 iters] min = 144.13ms max = 144.70ms median = 144.46ms mean = 144.46ms
Creating pytorch module: SwiftFormer_XS
(index: 985,  score: 11.914165), (index: 883,  score: 5.001730), (index: 310,  score: 4.622920), 
[580 iters] min =  34.42ms max =  34.59ms median =  34.50ms mean =  34.50ms
Creating pytorch module: SwiftFormer_S
(index: 985,  score: 12.528473), (index: 89,  score: 4.334188), (index: 720,  score: 4.178120), 
[397 iters] min =  50.30ms max =  50.48ms median =  50.38ms mean =  50.38ms
Creating pytorch module: SwiftFormer_L1
(index: 985,  score: 13.233627), (index: 309,  score: 3.921280), (index: 310,  score: 3.807575), 
[267 iters] min =  74.93ms max =  75.16ms median =  75.03ms mean =  75.03ms
Creating pytorch module: EMO_1M
(index: 985,  score: 10.011186), (index: 309,  score: 4.270289), (index: 310,  score: 3.913450), 
[479 iters] min =  41.64ms max =  41.99ms median =  41.77ms mean =  41.77ms
Creating pytorch module: EMO_2M
(index: 985,  score: 9.367956), (index: 309,  score: 3.259869), (index: 308,  score: 3.008148), 
[341 iters] min =  58.60ms max =  58.86ms median =  58.74ms mean =  58.74ms
Creating pytorch module: EMO_5M
(index: 985,  score: 9.141462), (index: 883,  score: 2.990551), (index: 308,  score: 2.454388), 
[211 iters] min =  94.92ms max =  95.38ms median =  95.12ms mean =  95.12ms
Creating pytorch module: EMO_6M
(index: 985,  score: 9.396774), (index: 883,  score: 2.240934), (index: 309,  score: 2.083858), 
[196 iters] min = 101.94ms max = 102.31ms median = 102.12ms mean = 102.12ms
Creating pytorch module: edgenext_xx_small
(index: 985,  score: 10.885462), (index: 309,  score: 4.954112), (index: 310,  score: 4.638609), 
[970 iters] min =  20.55ms max =  20.75ms median =  20.63ms mean =  20.64ms
Creating pytorch module: edgenext_x_small
(index: 985,  score: 9.799910), (index: 309,  score: 4.595184), (index: 308,  score: 3.817011), 
[521 iters] min =  38.31ms max =  38.54ms median =  38.44ms mean =  38.44ms
Creating pytorch module: edgenext_small
(index: 985,  score: 12.156297), (index: 309,  score: 4.532578), (index: 308,  score: 4.049804), 
[291 iters] min =  68.72ms max =  69.02ms median =  68.86ms mean =  68.86ms
Creating pytorch module: mobilevitv2_050
(index: 985,  score: 8.315773), (index: 309,  score: 2.612401), (index: 584,  score: 2.352643), 
[543 iters] min =  36.71ms max =  36.95ms median =  36.87ms mean =  36.87ms
Creating pytorch module: mobilevitv2_075
(index: 985,  score: 8.129786), (index: 309,  score: 2.389379), (index: 308,  score: 1.880310), 
[324 iters] min =  61.58ms max =  61.98ms median =  61.81ms mean =  61.81ms
Creating pytorch module: mobilevitv2_100
(index: 985,  score: 8.256278), (index: 557,  score: 2.220436), (index: 309,  score: 1.944911), 
[215 iters] min =  92.41ms max =  94.26ms median =  93.09ms mean =  93.11ms
Creating pytorch module: mobilevitv2_125
(index: 985,  score: 8.281981), (index: 309,  score: 1.962245), (index: 883,  score: 1.285464), 
[157 iters] min = 127.10ms max = 129.02ms median = 127.97ms mean = 127.99ms
Creating pytorch module: mobilevitv2_150
(index: 985,  score: 9.098922), (index: 308,  score: 2.259605), (index: 301,  score: 2.159040), 
[119 iters] min = 167.56ms max = 169.83ms median = 168.33ms mean = 168.46ms
Creating pytorch module: mobilevitv2_175
(index: 985,  score: 8.888676), (index: 494,  score: 2.104782), (index: 309,  score: 1.869408), 
[94 iters] min = 212.43ms max = 214.59ms median = 213.45ms mean = 213.51ms
Creating pytorch module: mobilevitv2_200
(index: 985,  score: 8.531368), (index: 883,  score: 2.248763), (index: 309,  score: 2.237854), 
[76 iters] min = 263.26ms max = 266.65ms median = 265.18ms mean = 265.05ms
Creating pytorch module: mobilevit_xx_small
(index: 985,  score: 12.652478), (index: 309,  score: 6.357600), (index: 308,  score: 6.236126), 
[600 iters] min =  33.29ms max =  33.42ms median =  33.35ms mean =  33.35ms
Creating pytorch module: mobilevit_x_small
(index: 985,  score: 12.998841), (index: 89,  score: 6.411970), (index: 308,  score: 5.775462), 
[263 iters] min =  75.98ms max =  76.44ms median =  76.26ms mean =  76.26ms
Creating pytorch module: mobilevit_small
(index: 985,  score: 10.661433), (index: 838,  score: 4.319452), (index: 309,  score: 4.076357), 
[184 iters] min = 108.65ms max = 109.15ms median = 109.00ms mean = 108.98ms
Creating pytorch module: LeViT_128S
(index: 985,  score: 11.427824), (index: 308,  score: 3.451133), (index: 309,  score: 3.319760), 
[1497 iters] min =  13.32ms max =  13.41ms median =  13.36ms mean =  13.37ms
Creating pytorch module: LeViT_128
(index: 985,  score: 11.089764), (index: 309,  score: 3.409033), (index: 113,  score: 3.385417), 
[1150 iters] min =  17.35ms max =  17.45ms median =  17.40ms mean =  17.40ms
Creating pytorch module: LeViT_192
(index: 985,  score: 11.594853), (index: 308,  score: 3.186353), (index: 644,  score: 3.177923), 
[840 iters] min =  23.77ms max =  23.86ms median =  23.82ms mean =  23.82ms
Creating pytorch module: LeViT_256
(index: 985,  score: 11.363823), (index: 108,  score: 3.341187), (index: 310,  score: 2.929486), 
[530 iters] min =  37.67ms max =  37.82ms median =  37.75ms mean =  37.75ms
Creating pytorch module: resnet50
(index: 985,  score: 7.495989), (index: 113,  score: -4.947912), (index: 310,  score: -5.267945), 
[165 iters] min = 121.50ms max = 121.72ms median = 121.60ms mean = 121.60ms
Creating pytorch module: mobilenetv3_large_100
(index: 985,  score: 9.592708), (index: 308,  score: 2.354277), (index: 310,  score: 2.337050), 
[631 iters] min =  31.55ms max =  31.85ms median =  31.73ms mean =  31.72ms
Creating pytorch module: tf_efficientnetv2_b0
(index: 985,  score: 9.554757), (index: 309,  score: 2.378345), (index: 108,  score: 2.289133), 
[329 iters] min =  60.71ms max =  60.98ms median =  60.79ms mean =  60.80ms
Creating pytorch module: tf_efficientnetv2_b1
(index: 985,  score: 9.484581), (index: 861,  score: 2.258524), (index: 309,  score: 2.134490), 
[241 iters] min =  83.03ms max =  83.28ms median =  83.14ms mean =  83.14ms
Creating pytorch module: tf_efficientnetv2_b2
(index: 985,  score: 9.816823), (index: 883,  score: 2.518671), (index: 113,  score: 2.046143), 
[182 iters] min = 109.90ms max = 110.18ms median = 110.02ms mean = 110.02ms
Creating pytorch module: tf_efficientnetv2_b3
(index: 985,  score: 9.089396), (index: 955,  score: 2.892823), (index: 947,  score: 2.188144), 
[117 iters] min = 171.79ms max = 172.36ms median = 172.04ms mean = 172.04ms
```
</details>

<details>
<summary>M1 firestorm @ 1 thread @ 3.0GHz mobile w/ openblas</summary>

```bash
$ OMP_NUM_THREADS=1 BACK=c MODEL=ALL make run-torch-perf
INFO: Using num_threads == 1
INFO: Using mobile CPU backend
Creating pytorch module: efficientformerv2_s0
(index: 985,  score: 11.767035), (index: 644,  score: 4.848308), (index: 108,  score: 3.925720), 
[698 iters] min =  28.61ms max =  28.79ms median =  28.69ms mean =  28.68ms
Creating pytorch module: efficientformerv2_s1
(index: 985,  score: 13.112425), (index: 89,  score: 4.162664), (index: 984,  score: 4.077536), 
[459 iters] min =  43.58ms max =  43.72ms median =  43.63ms mean =  43.63ms
Creating pytorch module: efficientformerv2_s2
(index: 985,  score: 12.485470), (index: 22,  score: 3.693244), (index: 309,  score: 3.692000), 
[269 iters] min =  74.48ms max =  74.66ms median =  74.56ms mean =  74.57ms
Creating pytorch module: SwiftFormer_XS
(index: 985,  score: 11.914167), (index: 883,  score: 5.001737), (index: 310,  score: 4.622924), 
[616 iters] min =  32.33ms max =  32.64ms median =  32.53ms mean =  32.50ms
Creating pytorch module: SwiftFormer_S
(index: 985,  score: 12.528477), (index: 89,  score: 4.334188), (index: 720,  score: 4.178122), 
[424 iters] min =  47.04ms max =  47.37ms median =  47.15ms mean =  47.17ms
Creating pytorch module: SwiftFormer_L1
(index: 985,  score: 13.233635), (index: 309,  score: 3.921287), (index: 310,  score: 3.807558), 
[280 iters] min =  71.34ms max =  71.67ms median =  71.45ms mean =  71.47ms
EMO_1M model doesn't exist!!!
EMO_2M model doesn't exist!!!
EMO_5M model doesn't exist!!!
EMO_6M model doesn't exist!!!
Creating pytorch module: edgenext_xx_small
(index: 985,  score: 10.885465), (index: 309,  score: 4.954110), (index: 310,  score: 4.638604), 
[1090 iters] min =  18.33ms max =  18.40ms median =  18.36ms mean =  18.36ms
Creating pytorch module: edgenext_x_small
(index: 985,  score: 9.799911), (index: 309,  score: 4.595185), (index: 308,  score: 3.817010), 
[572 iters] min =  34.98ms max =  35.09ms median =  35.02ms mean =  35.02ms
Creating pytorch module: edgenext_small
(index: 985,  score: 12.156294), (index: 309,  score: 4.532573), (index: 308,  score: 4.049802), 
[301 iters] min =  66.51ms max =  66.66ms median =  66.59ms mean =  66.59ms
mobilevitv2_050 model doesn't exist!!!
mobilevitv2_075 model doesn't exist!!!
mobilevitv2_100 model doesn't exist!!!
mobilevitv2_125 model doesn't exist!!!
mobilevitv2_150 model doesn't exist!!!
mobilevitv2_175 model doesn't exist!!!
mobilevitv2_200 model doesn't exist!!!
mobilevit_xx_small model doesn't exist!!!
mobilevit_x_small model doesn't exist!!!
mobilevit_small model doesn't exist!!!
Creating pytorch module: LeViT_128S
(index: 985,  score: 11.427816), (index: 308,  score: 3.451128), (index: 309,  score: 3.319762), 
[1671 iters] min =  11.94ms max =  12.01ms median =  11.97ms mean =  11.97ms
Creating pytorch module: LeViT_128
(index: 985,  score: 11.089766), (index: 309,  score: 3.409033), (index: 113,  score: 3.385415), 
[1240 iters] min =  16.09ms max =  16.18ms median =  16.13ms mean =  16.13ms
Creating pytorch module: LeViT_192
(index: 985,  score: 11.594851), (index: 308,  score: 3.186354), (index: 644,  score: 3.177923), 
[860 iters] min =  23.24ms max =  23.32ms median =  23.27ms mean =  23.27ms
Creating pytorch module: LeViT_256
(index: 985,  score: 11.363821), (index: 108,  score: 3.341193), (index: 310,  score: 2.929493), 
[517 iters] min =  38.64ms max =  38.78ms median =  38.67ms mean =  38.69ms
resnet50 model doesn't exist!!!
Creating pytorch module: mobilenetv3_large_100
(index: 985,  score: 9.592701), (index: 308,  score: 2.354276), (index: 310,  score: 2.337050), 
[1436 iters] min =  13.88ms max =  14.01ms median =  13.94ms mean =  13.93ms
Creating pytorch module: tf_efficientnetv2_b0
(index: 985,  score: 9.554751), (index: 309,  score: 2.378344), (index: 108,  score: 2.289130), 
[561 iters] min =  35.61ms max =  35.73ms median =  35.65ms mean =  35.65ms
Creating pytorch module: tf_efficientnetv2_b1
(index: 985,  score: 9.484585), (index: 861,  score: 2.258525), (index: 309,  score: 2.134489), 
[351 iters] min =  56.93ms max =  57.16ms median =  56.99ms mean =  56.99ms
Creating pytorch module: tf_efficientnetv2_b2
(index: 985,  score: 9.816826), (index: 883,  score: 2.518668), (index: 113,  score: 2.046140), 
[256 iters] min =  78.22ms max =  78.61ms median =  78.44ms mean =  78.43ms
Creating pytorch module: tf_efficientnetv2_b3
(index: 985,  score: 9.089395), (index: 955,  score: 2.892825), (index: 947,  score: 2.188146), 
[151 iters] min = 132.77ms max = 133.07ms median = 132.89ms mean = 132.90ms
```
</details>
