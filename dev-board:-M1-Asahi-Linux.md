

```bash
$ MODEL=ALL make run-torch-perf                                       
INFO: Using num_threads == 1
INFO: Using trace CPU backend
Creating pytorch module: efficientformerv2_s0
(index: 985,  score: 11.767041), (index: 644,  score: 4.848293), (index: 108,  score: 3.925723), 
[365 iters] min =  54.69ms max =  54.97ms median =  54.80ms mean =  54.81ms
Creating pytorch module: efficientformerv2_s1
(index: 985,  score: 13.112441), (index: 89,  score: 4.162665), (index: 984,  score: 4.077516), 
[245 iters] min =  81.61ms max =  81.98ms median =  81.76ms mean =  81.77ms
Creating pytorch module: efficientformerv2_s2
(index: 985,  score: 12.485484), (index: 22,  score: 3.693233), (index: 309,  score: 3.692008), 
[144 iters] min = 139.22ms max = 139.78ms median = 139.53ms mean = 139.53ms
Creating pytorch module: SwiftFormer_XS
(index: 985,  score: 11.914165), (index: 883,  score: 5.001727), (index: 310,  score: 4.622919), 
[547 iters] min =  36.52ms max =  36.77ms median =  36.58ms mean =  36.59ms
Creating pytorch module: SwiftFormer_S
(index: 985,  score: 12.528475), (index: 89,  score: 4.334196), (index: 720,  score: 4.178129), 
[369 iters] min =  54.22ms max =  54.53ms median =  54.33ms mean =  54.33ms
Creating pytorch module: SwiftFormer_L1
(index: 985,  score: 13.233630), (index: 309,  score: 3.921286), (index: 310,  score: 3.807566), 
[246 iters] min =  81.50ms max =  81.76ms median =  81.61ms mean =  81.61ms
Creating pytorch module: EMO_1M
(index: 985,  score: 10.011187), (index: 309,  score: 4.270289), (index: 310,  score: 3.913450), 
[493 iters] min =  40.50ms max =  40.95ms median =  40.59ms mean =  40.59ms
Creating pytorch module: EMO_2M
(index: 985,  score: 9.367955), (index: 309,  score: 3.259868), (index: 308,  score: 3.008149), 
[351 iters] min =  57.02ms max =  57.25ms median =  57.11ms mean =  57.11ms
Creating pytorch module: EMO_5M
(index: 985,  score: 9.141462), (index: 883,  score: 2.990551), (index: 308,  score: 2.454389), 
[213 iters] min =  93.87ms max =  94.29ms median =  94.06ms mean =  94.06ms
Creating pytorch module: EMO_6M
(index: 985,  score: 9.396772), (index: 883,  score: 2.240934), (index: 309,  score: 2.083860), 
[200 iters] min = 100.29ms max = 100.65ms median = 100.44ms mean = 100.44ms
Creating pytorch module: edgenext_xx_small
(index: 985,  score: 10.885465), (index: 309,  score: 4.954111), (index: 310,  score: 4.638608), 
[926 iters] min =  21.49ms max =  31.43ms median =  21.60ms mean =  21.60ms
Creating pytorch module: edgenext_x_small
(index: 985,  score: 9.799910), (index: 309,  score: 4.595184), (index: 308,  score: 3.817010), 
[494 iters] min =  40.47ms max =  40.70ms median =  40.54ms mean =  40.55ms
Creating pytorch module: edgenext_small
(index: 985,  score: 12.156289), (index: 309,  score: 4.532576), (index: 308,  score: 4.049803), 
[266 iters] min =  75.16ms max =  75.46ms median =  75.26ms mean =  75.27ms
Creating pytorch module: mobilevitv2_050
(index: 985,  score: 8.315772), (index: 309,  score: 2.612400), (index: 584,  score: 2.352643), 
[518 iters] min =  38.59ms max =  39.10ms median =  38.65ms mean =  38.66ms
Creating pytorch module: mobilevitv2_075
(index: 985,  score: 8.129786), (index: 309,  score: 2.389379), (index: 308,  score: 1.880310), 
[297 iters] min =  67.11ms max =  68.41ms median =  67.28ms mean =  67.41ms
Creating pytorch module: mobilevitv2_100
(index: 985,  score: 8.256277), (index: 557,  score: 2.220435), (index: 309,  score: 1.944912), 
[195 iters] min = 102.25ms max = 112.35ms median = 102.48ms mean = 102.69ms
Creating pytorch module: mobilevitv2_125
(index: 985,  score: 8.281981), (index: 309,  score: 1.962244), (index: 883,  score: 1.285464), 
[137 iters] min = 145.51ms max = 147.85ms median = 146.67ms mean = 146.69ms
Creating pytorch module: mobilevitv2_150
(index: 985,  score: 9.098921), (index: 308,  score: 2.259606), (index: 301,  score: 2.159040), 
[103 iters] min = 194.49ms max = 197.19ms median = 195.27ms mean = 195.28ms
Creating pytorch module: mobilevitv2_175
(index: 985,  score: 8.888680), (index: 494,  score: 2.104781), (index: 309,  score: 1.869409), 
[80 iters] min = 249.68ms max = 250.61ms median = 250.12ms mean = 250.13ms
Creating pytorch module: mobilevitv2_200
(index: 985,  score: 8.531368), (index: 883,  score: 2.248762), (index: 309,  score: 2.237853), 
[65 iters] min = 310.46ms max = 313.69ms median = 311.98ms mean = 312.05ms
Creating pytorch module: mobilevit_xx_small
(index: 985,  score: 12.652470), (index: 309,  score: 6.357602), (index: 308,  score: 6.236127), 
[567 iters] min =  35.22ms max =  47.69ms median =  35.29ms mean =  35.32ms
Creating pytorch module: mobilevit_x_small
(index: 985,  score: 12.998842), (index: 89,  score: 6.411971), (index: 308,  score: 5.775464), 
[249 iters] min =  80.41ms max =  80.72ms median =  80.50ms mean =  80.52ms
Creating pytorch module: mobilevit_small
(index: 985,  score: 10.661432), (index: 838,  score: 4.319452), (index: 309,  score: 4.076355), 
[168 iters] min = 119.23ms max = 119.64ms median = 119.41ms mean = 119.42ms
Creating pytorch module: LeViT_128S
(index: 985,  score: 11.427824), (index: 308,  score: 3.451135), (index: 309,  score: 3.319761), 
[1366 iters] min =  14.62ms max =  14.73ms median =  14.65ms mean =  14.65ms
Creating pytorch module: LeViT_128
(index: 985,  score: 11.089763), (index: 309,  score: 3.409035), (index: 113,  score: 3.385417), 
[1041 iters] min =  19.19ms max =  19.32ms median =  19.22ms mean =  19.22ms
Creating pytorch module: LeViT_192
(index: 985,  score: 11.594851), (index: 308,  score: 3.186355), (index: 644,  score: 3.177925), 
[730 iters] min =  27.36ms max =  27.62ms median =  27.40ms mean =  27.40ms
Creating pytorch module: LeViT_256
(index: 985,  score: 11.363823), (index: 108,  score: 3.341184), (index: 310,  score: 2.929485), 
[449 iters] min =  44.59ms max =  44.82ms median =  44.64ms mean =  44.64ms
Creating pytorch module: resnet50
(index: 985,  score: 7.495989), (index: 113,  score: -4.947911), (index: 310,  score: -5.267946), 
[139 iters] min = 144.13ms max = 144.72ms median = 144.29ms mean = 144.29ms
Creating pytorch module: mobilenetv3_large_100
(index: 985,  score: 9.592710), (index: 308,  score: 2.354277), (index: 310,  score: 2.337050), 
[672 iters] min =  29.62ms max =  29.86ms median =  29.77ms mean =  29.77ms
Creating pytorch module: tf_efficientnetv2_b0
(index: 985,  score: 9.554758), (index: 309,  score: 2.378345), (index: 108,  score: 2.289133), 
[334 iters] min =  59.95ms max =  60.18ms median =  60.04ms mean =  60.04ms
Creating pytorch module: tf_efficientnetv2_b1
(index: 985,  score: 9.484581), (index: 861,  score: 2.258525), (index: 309,  score: 2.134490), 
[235 iters] min =  85.21ms max =  85.53ms median =  85.33ms mean =  85.33ms
Creating pytorch module: tf_efficientnetv2_b2
(index: 985,  score: 9.816820), (index: 883,  score: 2.518671), (index: 113,  score: 2.046143), 
[176 iters] min = 113.57ms max = 114.00ms median = 113.74ms mean = 113.74ms
Creating pytorch module: tf_efficientnetv2_b3
(index: 985,  score: 9.089396), (index: 955,  score: 2.892823), (index: 947,  score: 2.188145), 
[111 iters] min = 180.85ms max = 181.36ms median = 181.12ms mean = 181.12ms
```