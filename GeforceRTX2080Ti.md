
## Contents
* [2020-01-10](#2020-01-10)
* [2020-01-07](#2020-01-07)

## 2020-01-10
### FP32 Accuracy mode only (Python)
```
# sh ./run_infer_geforcertx2080ti_fp32.sh 
[2020-01-10 07:28:12,487 infer.py:144 INFO] Running accuracy test...
[2020-01-10 07:28:12,487 infer.py:58 INFO] Running SSDMobileNet functionality test for engine [ ./build/engines/GeforceRTX2080Ti/ssd-small/SingleStream/ssd-small-SingleStream-gpu-b1-float32.plan ] with batch size 1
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
[TensorRT] VERBOSE: Deserialize required 1283583 microseconds.
[2020-01-10 07:28:14,026 runner.py:38 INFO] Binding Input
[2020-01-10 07:28:14,026 runner.py:38 INFO] Binding Postprocessor
[TensorRT] WARNING: TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
loading annotations into memory...
Done (t=0.40s)
creating index...
index created!
[2020-01-10 07:28:14,445 infer.py:85 INFO] Running validation on 100 images. Please wait...
[2020-01-10 07:28:14,459 infer.py:95 INFO] Batch 0 >> Inference time:  0.007466
[2020-01-10 07:28:14,462 infer.py:95 INFO] Batch 1 >> Inference time:  0.001644
[2020-01-10 07:28:14,464 infer.py:95 INFO] Batch 2 >> Inference time:  0.001649
[2020-01-10 07:28:14,467 infer.py:95 INFO] Batch 3 >> Inference time:  0.001646
[2020-01-10 07:28:14,469 infer.py:95 INFO] Batch 4 >> Inference time:  0.001648
[2020-01-10 07:28:14,471 infer.py:95 INFO] Batch 5 >> Inference time:  0.001648
[2020-01-10 07:28:14,474 infer.py:95 INFO] Batch 6 >> Inference time:  0.001639
[2020-01-10 07:28:14,476 infer.py:95 INFO] Batch 7 >> Inference time:  0.001646
[2020-01-10 07:28:14,478 infer.py:95 INFO] Batch 8 >> Inference time:  0.001654
[2020-01-10 07:28:14,480 infer.py:95 INFO] Batch 9 >> Inference time:  0.001646
[2020-01-10 07:28:14,483 infer.py:95 INFO] Batch 10 >> Inference time:  0.001652
[2020-01-10 07:28:14,485 infer.py:95 INFO] Batch 11 >> Inference time:  0.001659
[2020-01-10 07:28:14,488 infer.py:95 INFO] Batch 12 >> Inference time:  0.001640
[2020-01-10 07:28:14,490 infer.py:95 INFO] Batch 13 >> Inference time:  0.001658
[2020-01-10 07:28:14,493 infer.py:95 INFO] Batch 14 >> Inference time:  0.001639
[2020-01-10 07:28:14,495 infer.py:95 INFO] Batch 15 >> Inference time:  0.001652
[2020-01-10 07:28:14,497 infer.py:95 INFO] Batch 16 >> Inference time:  0.001640
[2020-01-10 07:28:14,499 infer.py:95 INFO] Batch 17 >> Inference time:  0.001649
[2020-01-10 07:28:14,502 infer.py:95 INFO] Batch 18 >> Inference time:  0.001654
[2020-01-10 07:28:14,504 infer.py:95 INFO] Batch 19 >> Inference time:  0.001655
[2020-01-10 07:28:14,507 infer.py:95 INFO] Batch 20 >> Inference time:  0.001646
[2020-01-10 07:28:14,509 infer.py:95 INFO] Batch 21 >> Inference time:  0.001652
[2020-01-10 07:28:14,511 infer.py:95 INFO] Batch 22 >> Inference time:  0.001646
[2020-01-10 07:28:14,514 infer.py:95 INFO] Batch 23 >> Inference time:  0.001653
[2020-01-10 07:28:14,516 infer.py:95 INFO] Batch 24 >> Inference time:  0.001647
[2020-01-10 07:28:14,519 infer.py:95 INFO] Batch 25 >> Inference time:  0.001640
[2020-01-10 07:28:14,521 infer.py:95 INFO] Batch 26 >> Inference time:  0.001638
[2020-01-10 07:28:14,523 infer.py:95 INFO] Batch 27 >> Inference time:  0.001652
[2020-01-10 07:28:14,525 infer.py:95 INFO] Batch 28 >> Inference time:  0.001641
[2020-01-10 07:28:14,528 infer.py:95 INFO] Batch 29 >> Inference time:  0.001645
[2020-01-10 07:28:14,530 infer.py:95 INFO] Batch 30 >> Inference time:  0.001640
[2020-01-10 07:28:14,532 infer.py:95 INFO] Batch 31 >> Inference time:  0.001646
[2020-01-10 07:28:14,534 infer.py:95 INFO] Batch 32 >> Inference time:  0.001640
[2020-01-10 07:28:14,537 infer.py:95 INFO] Batch 33 >> Inference time:  0.001645
[2020-01-10 07:28:14,539 infer.py:95 INFO] Batch 34 >> Inference time:  0.001646
[2020-01-10 07:28:14,541 infer.py:95 INFO] Batch 35 >> Inference time:  0.001649
[2020-01-10 07:28:14,543 infer.py:95 INFO] Batch 36 >> Inference time:  0.001646
[2020-01-10 07:28:14,546 infer.py:95 INFO] Batch 37 >> Inference time:  0.001646
[2020-01-10 07:28:14,548 infer.py:95 INFO] Batch 38 >> Inference time:  0.001642
[2020-01-10 07:28:14,551 infer.py:95 INFO] Batch 39 >> Inference time:  0.001651
[2020-01-10 07:28:14,553 infer.py:95 INFO] Batch 40 >> Inference time:  0.001642
[2020-01-10 07:28:14,555 infer.py:95 INFO] Batch 41 >> Inference time:  0.001646
[2020-01-10 07:28:14,557 infer.py:95 INFO] Batch 42 >> Inference time:  0.001647
[2020-01-10 07:28:14,560 infer.py:95 INFO] Batch 43 >> Inference time:  0.001645
[2020-01-10 07:28:14,562 infer.py:95 INFO] Batch 44 >> Inference time:  0.001652
[2020-01-10 07:28:14,564 infer.py:95 INFO] Batch 45 >> Inference time:  0.001645
[2020-01-10 07:28:14,567 infer.py:95 INFO] Batch 46 >> Inference time:  0.001646
[2020-01-10 07:28:14,569 infer.py:95 INFO] Batch 47 >> Inference time:  0.001648
[2020-01-10 07:28:14,571 infer.py:95 INFO] Batch 48 >> Inference time:  0.001647
[2020-01-10 07:28:14,574 infer.py:95 INFO] Batch 49 >> Inference time:  0.001697
[2020-01-10 07:28:14,576 infer.py:95 INFO] Batch 50 >> Inference time:  0.001649
[2020-01-10 07:28:14,579 infer.py:95 INFO] Batch 51 >> Inference time:  0.001663
[2020-01-10 07:28:14,581 infer.py:95 INFO] Batch 52 >> Inference time:  0.001648
[2020-01-10 07:28:14,583 infer.py:95 INFO] Batch 53 >> Inference time:  0.001647
[2020-01-10 07:28:14,586 infer.py:95 INFO] Batch 54 >> Inference time:  0.001645
[2020-01-10 07:28:14,588 infer.py:95 INFO] Batch 55 >> Inference time:  0.001646
[2020-01-10 07:28:14,590 infer.py:95 INFO] Batch 56 >> Inference time:  0.001654
[2020-01-10 07:28:14,592 infer.py:95 INFO] Batch 57 >> Inference time:  0.001653
[2020-01-10 07:28:14,595 infer.py:95 INFO] Batch 58 >> Inference time:  0.001646
[2020-01-10 07:28:14,597 infer.py:95 INFO] Batch 59 >> Inference time:  0.001651
[2020-01-10 07:28:14,599 infer.py:95 INFO] Batch 60 >> Inference time:  0.001647
[2020-01-10 07:28:14,602 infer.py:95 INFO] Batch 61 >> Inference time:  0.001648
[2020-01-10 07:28:14,604 infer.py:95 INFO] Batch 62 >> Inference time:  0.001647
[2020-01-10 07:28:14,606 infer.py:95 INFO] Batch 63 >> Inference time:  0.001651
[2020-01-10 07:28:14,609 infer.py:95 INFO] Batch 64 >> Inference time:  0.001641
[2020-01-10 07:28:14,611 infer.py:95 INFO] Batch 65 >> Inference time:  0.001650
[2020-01-10 07:28:14,613 infer.py:95 INFO] Batch 66 >> Inference time:  0.001647
[2020-01-10 07:28:14,615 infer.py:95 INFO] Batch 67 >> Inference time:  0.001650
[2020-01-10 07:28:14,618 infer.py:95 INFO] Batch 68 >> Inference time:  0.001657
[2020-01-10 07:28:14,620 infer.py:95 INFO] Batch 69 >> Inference time:  0.001702
[2020-01-10 07:28:14,623 infer.py:95 INFO] Batch 70 >> Inference time:  0.001697
[2020-01-10 07:28:14,626 infer.py:95 INFO] Batch 71 >> Inference time:  0.001691
[2020-01-10 07:28:14,628 infer.py:95 INFO] Batch 72 >> Inference time:  0.001656
[2020-01-10 07:28:14,630 infer.py:95 INFO] Batch 73 >> Inference time:  0.001653
[2020-01-10 07:28:14,633 infer.py:95 INFO] Batch 74 >> Inference time:  0.001649
[2020-01-10 07:28:14,635 infer.py:95 INFO] Batch 75 >> Inference time:  0.001647
[2020-01-10 07:28:14,637 infer.py:95 INFO] Batch 76 >> Inference time:  0.001650
[2020-01-10 07:28:14,640 infer.py:95 INFO] Batch 77 >> Inference time:  0.001664
[2020-01-10 07:28:14,643 infer.py:95 INFO] Batch 78 >> Inference time:  0.001643
[2020-01-10 07:28:14,645 infer.py:95 INFO] Batch 79 >> Inference time:  0.001648
[2020-01-10 07:28:14,647 infer.py:95 INFO] Batch 80 >> Inference time:  0.001649
[2020-01-10 07:28:14,650 infer.py:95 INFO] Batch 81 >> Inference time:  0.001652
[2020-01-10 07:28:14,652 infer.py:95 INFO] Batch 82 >> Inference time:  0.001645
[2020-01-10 07:28:14,654 infer.py:95 INFO] Batch 83 >> Inference time:  0.001652
[2020-01-10 07:28:14,656 infer.py:95 INFO] Batch 84 >> Inference time:  0.001642
[2020-01-10 07:28:14,658 infer.py:95 INFO] Batch 85 >> Inference time:  0.001413
[2020-01-10 07:28:14,660 infer.py:95 INFO] Batch 86 >> Inference time:  0.001296
[2020-01-10 07:28:14,662 infer.py:95 INFO] Batch 87 >> Inference time:  0.001296
[2020-01-10 07:28:14,664 infer.py:95 INFO] Batch 88 >> Inference time:  0.001296
[2020-01-10 07:28:14,666 infer.py:95 INFO] Batch 89 >> Inference time:  0.001295
[2020-01-10 07:28:14,668 infer.py:95 INFO] Batch 90 >> Inference time:  0.001299
[2020-01-10 07:28:14,670 infer.py:95 INFO] Batch 91 >> Inference time:  0.001302
[2020-01-10 07:28:14,672 infer.py:95 INFO] Batch 92 >> Inference time:  0.001297
[2020-01-10 07:28:14,674 infer.py:95 INFO] Batch 93 >> Inference time:  0.001299
[2020-01-10 07:28:14,676 infer.py:95 INFO] Batch 94 >> Inference time:  0.001292
[2020-01-10 07:28:14,678 infer.py:95 INFO] Batch 95 >> Inference time:  0.001303
[2020-01-10 07:28:14,680 infer.py:95 INFO] Batch 96 >> Inference time:  0.001288
[2020-01-10 07:28:14,682 infer.py:95 INFO] Batch 97 >> Inference time:  0.001298
[2020-01-10 07:28:14,684 infer.py:95 INFO] Batch 98 >> Inference time:  0.001292
[2020-01-10 07:28:14,686 infer.py:95 INFO] Batch 99 >> Inference time:  0.001298
Loading and preparing results...
DONE (t=0.00s)
creating index...
index created!
Running per image evaluation...
Evaluate annotation type *bbox*
DONE (t=0.29s).
Accumulating evaluation results...
DONE (t=0.32s).
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.301
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.440
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.333
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.022
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.214
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.623
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.255
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.317
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.318
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.025
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.216
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.659
[2020-01-10 07:28:15,312 infer.py:139 INFO] Get mAP score = 0.300559 Target = 0.223860

```
## 2020-01-07
### Performance mode only (C++)
```sh
root@35192637cbac:/inference_results_v0.5/closed/NVIDIA# sh run_harness.sh 
[2020-01-07 12:03:52,643 main.py:291 INFO] Using config files: measurements/GeforceRTX2080Ti/ssd-small/SingleStream/config.json
[2020-01-07 12:03:52,643 __init__.py:142 INFO] Parsing config file measurements/GeforceRTX2080Ti/ssd-small/SingleStream/config.json ...
[2020-01-07 12:03:52,643 main.py:295 INFO] Processing config "GeforceRTX2080Ti_ssd-small_SingleStream"
[2020-01-07 12:03:52,643 main.py:111 INFO] Running harness for ssd-small benchmark in SingleStream scenario...
{'gpu_batch_size': 1, 'gpu_single_stream_expected_latency_ns': 1621000, 'input_dtype': 'int8', 'input_format': 'chw4', 'map_path': 'data_maps/coco/val_map.txt', 'precision': 'int8', 'tensor_path': '${PREPROCESSED_DATA_DIR}/coco/val2017/SSDMobileNet/int8_chw4', 'use_graphs': False, 'system_id': 'GeforceRTX2080Ti', 'scenario': 'SingleStream', 'benchmark': 'ssd-small', 'config_name': 'GeforceRTX2080Ti_ssd-small_SingleStream', 'log_dir': '/mnt/home/jylee/work2/mlperf/inference_results_v0.5/closed/NVIDIA/build/logs/2020.01.07-12.03.52'}
[2020-01-07 12:03:52,645 __init__.py:42 INFO] Running command: ./build/bin/harness_default --plugins="build/plugins/NMSOptPlugin/libnmsoptplugin.so" --logfile_outdir="/mnt/home/jylee/work2/mlperf/inference_results_v0.5/closed/NVIDIA/build/logs/2020.01.07-12.03.52/GeforceRTX2080Ti/ssd-small/SingleStream" --logfile_prefix="mlperf_log_" --use_graphs=false --gpu_batch_size=1 --map_path="data_maps/coco/val_map.txt" --tensor_path="${PREPROCESSED_DATA_DIR}/coco/val2017/SSDMobileNet/int8_chw4" --gpu_engines="./build/engines/GeforceRTX2080Ti/ssd-small/SingleStream/ssd-small-SingleStream-gpu-b1-int8.plan" --performance_sample_count=256 --max_dlas=0 --single_stream_expected_latency_ns=1621000 --mlperf_conf_path="measurements/GeforceRTX2080Ti/ssd-small/SingleStream/mlperf.conf" --user_conf_path="measurements/GeforceRTX2080Ti/ssd-small/SingleStream/user.conf" --scenario SingleStream --model ssd-small --response_postprocess coco
&&&& RUNNING Default_Harness # ./build/bin/harness_default
[I] mlperf.conf path: measurements/GeforceRTX2080Ti/ssd-small/SingleStream/mlperf.conf
[I] user.conf path: measurements/GeforceRTX2080Ti/ssd-small/SingleStream/user.conf
[W] [TRT] TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[I] Device:0: ./build/engines/GeforceRTX2080Ti/ssd-small/SingleStream/ssd-small-SingleStream-gpu-b1-int8.plan has been successfully loaded.
[W] [TRT] TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[W] [TRT] TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[W] [TRT] TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[W] [TRT] TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
[I] Creating batcher thread: 0 EnableBatcherThreadPerDevice: false
Starting warmup. Running for a minimum of 5 seconds.
Finished warmup. Ran for 5.00763s.
================================================
MLPerf Results Summary
================================================
SUT name : LWIS_Server
Scenario : Single Stream
Mode     : Performance
90th percentile latency (ns) : 653294
Result is : INVALID
  Min duration satisfied : NO
  Min queries satisfied : Yes
Recommendations:
 * Decrease the expected latency so the loadgen pre-generates more queries.

================================================
Additional Stats
================================================
QPS w/ loadgen overhead         : 1574.22
QPS w/o loadgen overhead        : 1604.91

Min latency (ns)                : 572597
Max latency (ns)                : 6675639
Mean latency (ns)               : 623088
50.00 percentile latency (ns)   : 618265
90.00 percentile latency (ns)   : 653294
95.00 percentile latency (ns)   : 666952
97.00 percentile latency (ns)   : 674364
99.00 percentile latency (ns)   : 695681
99.90 percentile latency (ns)   : 1104913

================================================
Test Parameters Used
================================================
samples_per_query : 1
target_qps : 616.903
target_latency (ns): 0
max_async_queries : 1
min_duration (ms): 60000
max_duration (ms): 0
min_query_count : 1024
max_query_count : 0
qsl_rng_seed : 3133965575612453542
sample_index_rng_seed : 665484352860916858
schedule_rng_seed : 3622009729038561421
accuracy_log_rng_seed : 0
accuracy_log_probability : 0
print_timestamps : false
performance_issue_unique : false
performance_issue_same : false
performance_issue_same_index : 0
performance_sample_count : 256

No warnings encountered during test.

1 ERROR encountered. See detailed log.
Device Device:0 processed:
  74030 batches of size 1
  Memcpy Calls: 0
  PerSampleCudaMemcpy Calls: 0
  BatchedCudaMemcpy Calls: 74030
&&&& PASSED Default_Harness # ./build/bin/harness_default
[2020-01-07 12:04:46,713 main.py:142 INFO] Result: 90th percentile latency (ns) : 653294 and Result is : INVALID

======================= Perf harness results: =======================

GeforceRTX2080Ti-SingleStream:
    ssd-small: 90th percentile latency (ns) : 653294 and Result is : INVALID


======================= Accuracy results: =======================

GeforceRTX2080Ti-SingleStream:
    ssd-small: No accuracy results in PerformanceOnly mode.
```
### Inference Only (Python)
```sh
root@35192637cbac:/inference_results_v0.5/closed/NVIDIA# sh run_infer_geforcertx2080ti.sh 
[2020-01-07 12:26:52,944 infer.py:144 INFO] Running accuracy test...
[2020-01-07 12:26:52,944 infer.py:58 INFO] Running SSDMobileNet functionality test for engine [ ./build/engines/GeforceRTX2080Ti/ssd-small/SingleStream/ssd-small-SingleStream-gpu-b1-int8.plan ] with batch size 1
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
[TensorRT] VERBOSE: Deserialize required 1216182 microseconds.
[2020-01-07 12:26:54,406 runner.py:38 INFO] Binding Input
[2020-01-07 12:26:54,421 runner.py:38 INFO] Binding Postprocessor
[TensorRT] WARNING: TensorRT was linked against cuBLAS 10.2.0 but loaded cuBLAS 10.1.0
loading annotations into memory...
Done (t=0.40s)
creating index...
index created!
[2020-01-07 12:26:54,845 infer.py:85 INFO] Running validation on 100 images. Please wait...
[2020-01-07 12:26:54,858 infer.py:95 INFO] Batch 0 >> Inference time:  0.006898
[2020-01-07 12:26:54,860 infer.py:95 INFO] Batch 1 >> Inference time:  0.000735
[2020-01-07 12:26:54,861 infer.py:95 INFO] Batch 2 >> Inference time:  0.000728
[2020-01-07 12:26:54,862 infer.py:95 INFO] Batch 3 >> Inference time:  0.000731
[2020-01-07 12:26:54,863 infer.py:95 INFO] Batch 4 >> Inference time:  0.000727
[2020-01-07 12:26:54,865 infer.py:95 INFO] Batch 5 >> Inference time:  0.000722
[2020-01-07 12:26:54,866 infer.py:95 INFO] Batch 6 >> Inference time:  0.000725
[2020-01-07 12:26:54,867 infer.py:95 INFO] Batch 7 >> Inference time:  0.000726
[2020-01-07 12:26:54,868 infer.py:95 INFO] Batch 8 >> Inference time:  0.000731
[2020-01-07 12:26:54,869 infer.py:95 INFO] Batch 9 >> Inference time:  0.000732

...

[2020-01-07 12:26:54,969 infer.py:95 INFO] Batch 90 >> Inference time:  0.000722
[2020-01-07 12:26:54,970 infer.py:95 INFO] Batch 91 >> Inference time:  0.000726
[2020-01-07 12:26:54,971 infer.py:95 INFO] Batch 92 >> Inference time:  0.000723
[2020-01-07 12:26:54,973 infer.py:95 INFO] Batch 93 >> Inference time:  0.000723
[2020-01-07 12:26:54,974 infer.py:95 INFO] Batch 94 >> Inference time:  0.000728
[2020-01-07 12:26:54,975 infer.py:95 INFO] Batch 95 >> Inference time:  0.000730
[2020-01-07 12:26:54,976 infer.py:95 INFO] Batch 96 >> Inference time:  0.000731
[2020-01-07 12:26:54,978 infer.py:95 INFO] Batch 97 >> Inference time:  0.000729
[2020-01-07 12:26:54,979 infer.py:95 INFO] Batch 98 >> Inference time:  0.000731
[2020-01-07 12:26:54,980 infer.py:95 INFO] Batch 99 >> Inference time:  0.000724
Loading and preparing results...
DONE (t=0.00s)
creating index...
index created!
Running per image evaluation...
Evaluate annotation type *bbox*
DONE (t=0.29s).
Accumulating evaluation results...
DONE (t=0.32s).
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.295
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.422
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.327
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.024
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.209
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.626
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.253
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.312
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.314
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.027
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.212
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.656
[2020-01-07 12:26:55,610 infer.py:139 INFO] Get mAP score = 0.295377 Target = 0.223860

```