# MLPerf5.0
https://github.com/mlperf/inference_results_v0.5

# MLPerf5.0 for NVIDIA
https://github.com/mlperf/inference_results_v0.5/tree/master/closed/NVIDIA
## References
* devblog article about MLPerf 5.0 and TensorRT ([Link](https://devblogs.nvidia.com/nvidia-mlperf-v05-ai-inference/))
  * SSD-MobileNetV1 300x300

  |     | Single Stream | Multi Stream |
  | --- | --- | --- |
  | SSD MobileNet-v1 | 665 fps | 102 fps |
  | SSD ResNet-34 | 34 | 2 |
* devblog article about MLPerf 5.0 and TensorRT and SSD-MobileNetV2 ([Link](https://devblogs.nvidia.com/jetson-xavier-nx-the-worlds-smallest-ai-supercomputer/#disqus_thread))
  * ~About 2500fps~
  ```
  Jetson Xavier NX achieves up to 15X higher performance than Jetson TX2, with the same power and in a 25% 
  smaller footprint. During these benchmarks, each platform was run with maximum performance (MAX-N mode for 
  Jetson AGX Xavier, 15W for Xavier NX and TX2, and 10W for Nano). The maximum throughput was obtained with batch 
  sizes not exceeding a latency threshold of 16ms, otherwise a batch size of one was used for networks where the 
  platform exceeded this latency threshold. This methodology provides a balance between deterministic low-latency 
  requirements for realtime applications and also maximum performance for multi-stream use-case scenarios. 

  On Jetson Xavier NX and Jetson AGX Xavier, both NVDLA engines and the GPU were run simultaneously with INT8 
  precision, while on Jetson Nano and Jetson TX2 the GPU was run with FP16 precision.  The Volta architecture GPU 
  with Tensor Cores in Jetson Xavier NX is capable of up to 12.3 TOPS of compute, while the module’s DLA engines 
  produce up to 4.5 TOPS each. 
  ```

## Trouble Shootings
### Preprocess
```sh
python3 scripts/preprocess_data.py --data_dir="$$DATA_DIR" --output_dir="$$PREPROCESSED_DATA_DIR" --benchmark=ssd-small
```
### libcublas10 initialization failed
```
downgrade libcublas10 == 10.1.105
```