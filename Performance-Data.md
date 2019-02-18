## System 1

|            |     |
|------------|-----|
|**CPU** | Intel(R) Core(TM) i5-4250U CPU @ 1.30GHz |
|**GPU** | Mesa DRI Intel(R) Haswell Mobile  |
|**Graphics Driver** |3.0 Mesa 17.0.7 |
|**Device Name** |Intel RealSense D435 |

**Stream Type**: Depth, **Resolution**: 1280 x 720

|Filter Name |Step |Median(m)   |Mean(m)  |STD(m)  |Max(m)  | Max FPS |
|------------|-----|------------|---------|--------|--------|---------|
|colorizer |Calculate |12.379 |12.354 |0.936 |17.413 |60 ![60](https://placehold.it/15/6fe837/000000?text=+) |
|pointcloud |Calculate |1.811 |2.086 |1.790 |22.817 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|spatial_filter |Calculate |59.374 |61.497 |6.865 |97.158 |6 ![6](https://placehold.it/15/d6a726/000000?text=+) |
|temporal_filter |Calculate |5.125 |5.262 |0.673 |7.091 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|disparity_transform |Calculate |3.537 |3.629 |0.472 |6.992 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|threshold_filter |Calculate |2.064 |2.167 |0.386 |3.461 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|decimation_filter |Calculate |4.531 |4.511 |0.662 |6.038 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|gl::colorizer | Upload |3.168 |3.256 |0.884 |6.676 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.405 |0.459 |0.356 |3.846 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Download |16.130 |15.934 |3.144 |24.139 |30 ![30](https://placehold.it/15/82c13e/000000?text=+) |
| |**Total** |19.843 |19.650 |3.745 |28.867 |30 ![30](https://placehold.it/15/82c13e/000000?text=+) |
|gl::pointcloud | Upload |2.475 |2.678 |0.853 |8.086 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.078 |0.218 |1.620 |19.986 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |**Total** |2.557 |2.898 |2.057 |25.918 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |

**Stream Type**: Color, **Resolution**: 1920 x 1080

|Filter Name |Step |Median(m)   |Mean(m)  |STD(m)  |Max(m)  | Max FPS |
|------------|-----|------------|---------|--------|--------|---------|
|yuy_decoder |Calculate |3.236 |3.253 |0.345 |6.468 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|gl::yuy_decoder | Upload |2.369 |2.398 |0.284 |4.919 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.341 |0.413 |0.609 |7.742 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Download |26.422 |26.102 |3.683 |36.740 |30 ![30](https://placehold.it/15/82c13e/000000?text=+) |
| |**Total** |29.302 |28.914 |3.811 |39.423 |15 ![15](https://placehold.it/15/eff70c/000000?text=+) |

## System 2


|            |     |
|------------|-----|
|**CPU** |Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz |
|**GPU** | Quadro K600/PCIe/SSE2 |
|**Graphics Driver** |4.5.0 NVIDIA 369.09 |
|**Device Name** |Intel RealSense D435 |

**Stream Type**: Depth, **Resolution**: 1280 x 720

|Filter Name |Step |Median(m)   |Mean(m)  |STD(m)  |Max(m)  | Max FPS |
|------------|-----|------------|---------|--------|--------|---------|
|colorizer |Calculate |11.447 |11.564 |0.465 |13.114 |60 ![60](https://placehold.it/15/6fe837/000000?text=+) |
|pointcloud |Calculate |0.944 |1.145 |1.423 |18.335 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|spatial_filter |Calculate |35.835 |35.948 |0.662 |39.537 |15 ![15](https://placehold.it/15/eff70c/000000?text=+) |
|temporal_filter |Calculate |3.336 |3.435 |0.232 |4.547 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|disparity_transform |Calculate |4.573 |4.619 |0.253 |6.136 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|threshold_filter |Calculate |1.310 |1.368 |0.150 |1.962 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|decimation_filter |Calculate |2.732 |2.815 |0.242 |4.420 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|gl::colorizer | Upload |1.511 |1.596 |0.276 |3.660 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.302 |0.345 |0.310 |4.055 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Download |4.113 |4.277 |0.398 |5.688 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |**Total** |5.939 |6.219 |0.742 |12.322 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|gl::pointcloud | Upload |1.493 |1.587 |0.283 |2.970 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.478 |0.565 |0.808 |10.345 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |**Total** |1.978 |2.153 |0.955 |13.037 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |

**Stream Type**: Color, **Resolution**: 1920 x 1080

|Filter Name |Step |Median(m)   |Mean(m)  |STD(m)  |Max(m)  | Max FPS |
|------------|-----|------------|---------|--------|--------|---------|
|yuy_decoder |Calculate |1.495 |1.549 |0.197 |3.530 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
|gl::yuy_decoder | Upload |0.994 |1.057 |0.206 |2.818 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Calculate |0.274 |0.338 |0.426 |5.390 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |Download |6.091 |6.114 |0.472 |7.352 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
| |**Total** |7.423 |7.510 |0.806 |14.878 |90 ![90](https://placehold.it/15/35ff4d/000000?text=+) |
