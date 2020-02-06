#Performance Without Preprocessing for COCO 91 Classes

## Xavier

## Geforce RTX 2080 Ti
|     | TRT SSD MobilenetV1 | TRT SSD MobilenetV2 | TRT SSDLite MobilenetV2 |
| --- | --- | --- | --- |
| Format | INT8 CHW4 | INT8 CHW4 | INT8 CHW4 |
| FPS (Latency)    |  1456.14 (0.68ms) | 667.89 (1.497ms)    | 1087.70 (0.919ms)|
| Accuracy         |  22.911% | 24.305% | 23.689% |
## Geforce GTX 1080 Ti