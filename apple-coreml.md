[apple Neural Engine](https://apple.fandom.com/wiki/Neural_Engine)

<img width="728" alt="image" src="https://github.com/YingkunZhou/EdgeTransformerPerf/assets/43129850/6bdf4a4c-ba0e-4364-8030-7ae637f46464">

| Model | M1 Mapping(C/G/N)<br /> M2 Mapping(C/G/N) | M1 | M2 | #params | GMACs
|:---------------|:----:|:---:|:--:|:--:|:--:|
| efficientformerv2_s0 |   4/0/213<br />0/0/217   |  76.2  | 76.1 |  3.5M    |   0.40G   |
| efficientformerv2_s1 |   4/0/255<br />0/0/259   |    | 79.8 |  6.1M    |   0.65G   |
| efficientformerv2_s2 |   4/0/389<br />0/0/393   |  82.1  | 82.0 | 12.6M    |   1.25G   |
||
| SwiftFormer_XS |   4/0/246<br />0/0/250   |  76.2  | 75.1 | 3.5M   |   0.4G   |
| SwiftFormer_S  |   4/0/271<br />0/0/275   |  78.4  | 78.2 | 6.1M   |   1.0G   |
| SwiftFormer_L1 |   4/0/276<br />0/0/280   |  80.6  | 81.8 |12.1M   |   1.6G   |
||
| EMO_1M  |   4/0/346<br />0/0/350   |  70.8  | 68.3 | 1.3M   |   0.26G   |
| EMO_2M  |   4/0/394<br />0/0/398   |  74.8  | 73.7 | 2.3M   |   0.44G   |
| EMO_5M  |   4/0/394<br />0/0/398   |  78.2  | 77.6 | 5.1M   |   0.90G   |
| EMO_6M  |   4/0/394<br />0/0/398   |  79.1  | 78.1 | 6.1M   |   0.96G   |
||
| edgenext_xx_small  |   2/163/110<br />0/167/108   |  70.8  | 70.7 | 1.3M   |   0.26G   |
| edgenext_x_small   |   2/199/128<br />0/203/126   |  74.8  | 74.7 | 2.3M   |   0.54G   |
| edgenext_small/usi |   2/267/60<br />0/199/130   |  80.6  | 79.9 | 5.6M   |   1.26G   |
||
| mobilevitv2_050  |   4/0/396<br />0/0/400   |  69.9  | 66.6 | 1.4M   |   0.5G   |
| mobilevitv2_075  |   4/0/396<br />0/0/400   |  75.1  | 74.3 | 2.9M   |   1.0G   |
| mobilevitv2_100  |   4/0/396<br />0/0/400   |  77.9  | 76.9 | 4.9M   |   1.8G   |
| mobilevitv2_125  |   4/0/396<br />0/0/400   |  79.2  | 80.7 | 7.5M   |   2.8G   |
| mobilevitv2_150  |   4/0/396<br />0/0/400   |  80.9  | 81.8 |10.6M   |   4.0G   |
| mobilevitv2_175  |   4/0/396<br />0/0/400   |  80.7  | 81.0 |14.3M   |   5.5G   |
| mobilevitv2_200  |   4/0/396<br />0/0/400   |  82.0  | 83.1 |18.4M   |   7.2G   |
||
| mobilevit_xx_small  |   4/0/381<br />0/0/385   |  68.9  | 66.5 | 1.3M   |   0.36G   |
| mobilevit_x_small   |   4/0/380<br />0/0/384   |  74.0  | 73.7 | 2.3M   |   0.89G   |
| mobilevit_small     |   4/0/380<br />0/0/384   |  77.6  | 77.9 | 5.6M   |   2.0 G   |
||
| LeViT_128S     |   2/266/30<br />0/273/25   |  75.9  | 76.1 | 7.8M   |   0.30G   |
| LeViT_128      |   2/338/30<br />0/345/25   |  79.4  | 78.1 | 9.2M   |   0.41G   |
| LeViT_192      |   2/339/29<br />0/337/33   |  79.6  | 79.6 | 11 M   |   0.66G   |
| LeViT_256      |   2/236/132<br />0/235/135 |  81.1  | 81.4 | 19 M   |   1.12G   |
||
|resnet50 | 4/0/122<br />0/0/126 | 79.6 | 81.3 | 25.6M | 4.1G |
||
|mobilenetv3_large_100 | 4/0/182<br />0/0/186 | 75.6 | 75.3 |  5.5M | 0.29G |
|tf_efficientnetv2_b0  | 4/0/217<br />0/0/221 |  | 76.7 |  7.1M | 0.72G |
|tf_efficientnetv2_b1  | 4/0/264<br />0/0/268 |  | 79.2 |  8.1M | 1.2G |
|tf_efficientnetv2_b2  | 4/0/276<br />0/0/280 |  | 80.4 | 10.1M | 1.7G |
|tf_efficientnetv2_b3  | 4/0/324<br />0/0/328 |  | 82.3 | 14.4M | 3.0G |
</details>