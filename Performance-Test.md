#Performance Without Preprocessing for COCO 91 Classes

## Xavier

## Geforce RTX 2080 Ti
|     | SSD Inception V2 | SSD MobilenetV1 | SSD MobilenetV2 | SSDLite MobilenetV2 |
| --- | --- | --- | --- | --- |
| Platform | TRT | TRT | TRT | TRT |
| Format | INT8 CHW4 | INT8 CHW4 | INT8 CHW4 | INT8 CHW4 |
| FPS (Latency)    | 500.89 (1.996ms) | 1456.14 (0.68ms) | 667.89 (1.497ms)    | 1087.70 (0.919ms)|
| Accuracy         | 27.554% | 22.911% | 24.305% | 23.689% |

## Geforce GTX 1080 Ti