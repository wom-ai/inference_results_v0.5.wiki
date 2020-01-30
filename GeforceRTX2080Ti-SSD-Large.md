## Contents
* [2020-01-30](#2020-01-30)

## 2020-01-30

### INT8 LINEAR Performance mode only (C++)

### INT8 LINEAR Inference
```sh
# sh run_infer_large_geforcertx2080ti_int8_linear.sh 
[2020-01-30 09:35:25,837 infer.py:137 INFO] Running accuracy test...
[TensorRT] VERBOSE: Plugin Creator registration succeeded - GridAnchor_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - NMS_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - Reorg_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - Region_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - Clip_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - LReLU_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - PriorBox_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - Normalize_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - RPROI_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - BatchedNMS_TRT
[TensorRT] VERBOSE: Plugin Creator registration succeeded - FlattenConcat_TRT
[TensorRT] WARNING: TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[TensorRT] VERBOSE: Deserialize required 1393290 microseconds.
[2020-01-30 09:35:27,505 runner.py:38 INFO] Binding input
[2020-01-30 09:35:27,505 runner.py:38 INFO] Binding NMS_0
[TensorRT] WARNING: TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
loading annotations into memory...
Done (t=0.45s)
creating index...
index created!
[2020-01-30 09:35:27,977 infer.py:68 INFO] Running validation on 100 images. Please wait...
[2020-01-30 09:35:27,998 infer.py:87 INFO] Batch 0 >> Inference time:  0.010165
[2020-01-30 09:35:28,010 infer.py:87 INFO] Batch 1 >> Inference time:  0.005486
[2020-01-30 09:35:28,022 infer.py:87 INFO] Batch 2 >> Inference time:  0.005503
[2020-01-30 09:35:28,034 infer.py:87 INFO] Batch 3 >> Inference time:  0.005512
[2020-01-30 09:35:28,045 infer.py:87 INFO] Batch 4 >> Inference time:  0.005523
[2020-01-30 09:35:28,057 infer.py:87 INFO] Batch 5 >> Inference time:  0.005453
[2020-01-30 09:35:28,069 infer.py:87 INFO] Batch 6 >> Inference time:  0.005463
[2020-01-30 09:35:28,080 infer.py:87 INFO] Batch 7 >> Inference time:  0.005533
[2020-01-30 09:35:28,091 infer.py:87 INFO] Batch 8 >> Inference time:  0.005446
[2020-01-30 09:35:28,102 infer.py:87 INFO] Batch 9 >> Inference time:  0.005482

...

[2020-01-30 09:35:28,974 infer.py:87 INFO] Batch 90 >> Inference time:  0.004283
[2020-01-30 09:35:28,985 infer.py:87 INFO] Batch 91 >> Inference time:  0.004278
[2020-01-30 09:35:28,995 infer.py:87 INFO] Batch 92 >> Inference time:  0.004291
[2020-01-30 09:35:29,005 infer.py:87 INFO] Batch 93 >> Inference time:  0.004247
[2020-01-30 09:35:29,016 infer.py:87 INFO] Batch 94 >> Inference time:  0.004285
[2020-01-30 09:35:29,026 infer.py:87 INFO] Batch 95 >> Inference time:  0.004282
[2020-01-30 09:35:29,037 infer.py:87 INFO] Batch 96 >> Inference time:  0.004242
[2020-01-30 09:35:29,047 infer.py:87 INFO] Batch 97 >> Inference time:  0.004283
[2020-01-30 09:35:29,058 infer.py:87 INFO] Batch 98 >> Inference time:  0.004273
[2020-01-30 09:35:29,068 infer.py:87 INFO] Batch 99 >> Inference time:  0.004268
Loading and preparing results...
DONE (t=0.11s)
creating index...
index created!
Running per image evaluation...
Evaluate annotation type *bbox*
DONE (t=1.50s).
Accumulating evaluation results...
DONE (t=0.53s).
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.266
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.471
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.261
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.138
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.362
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.349
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.248
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.368
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.391
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.206
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.497
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.484
[2020-01-30 09:35:31,560 infer.py:131 INFO] Get mAP score = 0.265670 Target = 0.200000
```