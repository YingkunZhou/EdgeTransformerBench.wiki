[apple Neural Engine](https://apple.fandom.com/wiki/Neural_Engine)

<img width="728" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/6bdf4a4c-ba0e-4364-8030-7ae637f46464">

| Model | M1 Mapping(C/G/N)<br /> M2 Mapping(C/G/N) | ALL(ms) | CPU_AND_GPU(ms) | #params | GMACs
|:---------------|:----:|:---:|:--:|:--:|:--:|
| efficientformerv2_s0 |   4/0/213<br />0/0/217   |  0.51  | 7.08 |  3.5M    |   0.40G   |
| efficientformerv2_s1 |   4/0/255<br />0/0/259   |  0.62  | 7.81 |  6.1M    |   0.65G   |
| efficientformerv2_s2 |   4/0/389<br />0/0/393   |  0.94  | 8.43 | 12.6M    |   1.25G   |
||
| SwiftFormer_XS |   4/0/246<br />0/0/250   |  0.63  | 7.01 | 3.5M   |   0.4G   |
| SwiftFormer_S  |   4/0/271<br />0/0/275   |  0.73  | 8.26 | 6.1M   |   1.0G   |
| SwiftFormer_L1 |   4/0/276<br />0/0/280   |  0.98  | 10.66 |12.1M   |   1.6G   |
||
| EMO_1M  |   4/0/346<br />0/0/350   |  2.70  | 6.43 | 1.3M   |   0.26G   |
| EMO_2M  |   4/0/394<br />0/0/398   |  4.29  | 7.20 | 2.3M   |   0.44G   |
| EMO_5M  |   4/0/394<br />0/0/398   |  7.80  | 7.46 | 5.1M   |   0.90G   |
| EMO_6M  |   4/0/394<br />0/0/398   |  8.02  | 7.43 | 6.1M   |   0.96G   |
||
| edgenext_xx_small  |   2/163/110<br />0/167/108   |  4.69  | 5.49 | 1.3M   |   0.26G   |
| edgenext_x_small   |   2/199/128<br />0/203/126   |  6.81  | 6.45 | 2.3M   |   0.54G   |
| edgenext_small/usi |   2/267/60<br />0/199/130   |  9.11  | 7.41 | 5.6M   |   1.26G   |
||
| mobilevitv2_050  |   4/0/396<br />0/0/400   |  0.64  | 4.87 | 1.4M   |   0.5G   |
| mobilevitv2_075  |   4/0/396<br />0/0/400   |  0.93  | 7.59 | 2.9M   |   1.0G   |
| mobilevitv2_100  |   4/0/396<br />0/0/400   |  1.32  | 7.10 | 4.9M   |   1.8G   |
| mobilevitv2_125  |   4/0/396<br />0/0/400   |  1.62  | 7.66 | 7.5M   |   2.8G   |
| mobilevitv2_150  |   4/0/396<br />0/0/400   |  2.06  | 9.13 |10.6M   |   4.0G   |
| mobilevitv2_175  |   4/0/396<br />0/0/400   |  2.46  | 11.88 |14.3M   |   5.5G   |
| mobilevitv2_200  |   4/0/396<br />0/0/400   |  2.88  | 13.00 |18.4M   |   7.2G   |
||
| mobilevit_xx_small  |   4/0/381<br />0/0/385   |  1.30  | 5.74 | 1.3M   |   0.36G   |
| mobilevit_x_small   |   4/0/380<br />0/0/384   |  1.79  | 7.19 | 2.3M   |   0.89G   |
| mobilevit_small     |   4/0/380<br />0/0/384   |  2.48  | 7.36 | 5.6M   |   2.0 G   |
||
| LeViT_128S     |   2/266/30<br />0/273/25   |  5.32  | 5.20 | 7.8M   |   0.30G   |
| LeViT_128      |   2/338/30<br />0/345/25   |  6.46  | 3.64 | 9.2M   |   0.41G   |
| LeViT_192      |   2/339/29<br />0/337/33   |  7.39  | 4.61 | 11 M   |   0.66G   |
| LeViT_256      |   2/236/132<br />0/235/135 |  6.72  | 6.70 | 19 M   |   1.12G   |
||
|resnet50 | 4/0/122<br />0/0/126 | 1.33 | 11.25 | 25.6M | 4.1G |
||
|mobilenetv3_large_100 | 4/0/182<br />0/0/186 | 0.41 | 6.31 |  5.5M | 0.29G |
|tf_efficientnetv2_b0  | 4/0/217<br />0/0/221 | 0.51 | 6.35 |  7.1M | 0.72G |
|tf_efficientnetv2_b1  | 4/0/264<br />0/0/268 | 0.63 | 7.15 |  8.1M | 1.2G |
|tf_efficientnetv2_b2  | 4/0/276<br />0/0/280 | 0.88 | 7.25 | 10.1M | 1.7G |
|tf_efficientnetv2_b3  | 4/0/324<br />0/0/328 | 1.22 | 10.13 | 14.4M | 3.0G |
</details>