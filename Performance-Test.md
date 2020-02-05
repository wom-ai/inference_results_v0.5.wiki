#Performance Without Preprocessing for COCO 91 Classes

## Xavier

## Geforce RTX 2080 Ti
|     | TRT SSD MobilenetV1 | TRT SSD MobilenetV2 | TRT SSDLite MobilenetV2 |
| --- | --- | --- | --- |
| Format | INT8 CHW4 | INT8 CHW4 | INT8 CHW4 |
| FPS (Latency)    |  1456.14 (0.68ms) | 526.38 (1.90ms)    | 1087.70 (0.919ms)|
| Accuracy         |  22.911% | 24.467% | 23.689% |
## Geforce GTX 1080 Ti