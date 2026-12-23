|                   | dcgan   | stylegan   | stylegan_perc   |
|:------------------|:--------|:-----------|:----------------|
| model             | dcgan   | stylegan   | stylegan        |
| resolution        | 64      | 64         | 64              |
| z_dim             | 128     | 256        | 256             |
| w_dim             | 128     | 256        | 256             |
| batch_size        | 128     | 64         | 64              |
| epochs            | 20      | 20         | 20              |
| lr_g              | 0.0002  | 0.002      | 0.002           |
| lr_d              | 0.0002  | 0.002      | 0.002           |
| beta1             | 0.5     | 0.0        | 0.0             |
| beta2             | 0.999   | 0.99       | 0.99            |
| r1_gamma          | 0.0     | 1.0        | 1.0             |
| r1_every          | 16      | 16         | 16              |
| style_mix_prob    | 0.0     | 0.5        | 0.5             |
| perceptual_weight | 0.0     | 0.0        | 0.1             |
| ema_kimg          | 10.0    | 10.0       | 10.0            |
| amp               | True    | True       | True            |
| seed              | 42      | 42         | 42              |
| sample_every      | 1       | 1          | 1               |
| fid_every         | 5       | 5          | 5               |
| fid_samples       | 5000    | 5000       | 5000            |