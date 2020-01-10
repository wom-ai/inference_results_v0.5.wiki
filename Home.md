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

## Comparisions
### GeforceRTX2080Ti + ssd-small (SSDMobileNet) + SingleStream
  |     | inference time | Accuracy |
  | --- | --- | --- |
  | int8_chw4 | 0.65 - 0.75ms | mAP score = 0.295377 |
  | fp32 | 1.6 ms| mAP score = 0.300559 |

## Trouble Shootings
### Preprocess
```sh
python3 scripts/preprocess_data.py --data_dir="$$DATA_DIR" --output_dir="$$PREPROCESSED_DATA_DIR" --benchmark=ssd-small
```
### libcublas10 initialization failed
* solution: downgrade libcublas-dev, libcublas10 == 10.1.x from 10.2.x
```
# apt-get install libcublas-dev=10.1.0.105-1
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following packages will be DOWNGRADED:
  libcublas-dev
0 upgraded, 0 newly installed, 1 downgraded, 0 to remove and 256 not upgraded.
Need to get 39.9 MB of archives.
After this operation, 1112 kB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64  libcublas-dev 10.1.0.105-1 [39.9 MB]
Fetched 39.9 MB in 1s (39.1 MB/s)        
debconf: unable to initialize frontend: Dialog
debconf: (No usable dialog-like program is installed, so the dialog based frontend cannot be used. at /usr/share/perl5/Debconf/FrontEnd/Dialog.pm line 76, <> line 1.)
debconf: falling back to frontend: Readline
dpkg: warning: downgrading libcublas-dev from 10.2.2.89-1 to 10.1.0.105-1
(Reading database ... 23030 files and directories currently installed.)
Preparing to unpack .../libcublas-dev_10.1.0.105-1_amd64.deb ...
Unpacking libcublas-dev (10.1.0.105-1) over (10.2.2.89-1) ...
Setting up libcublas-dev (10.1.0.105-1) ...

# apt-get install libcublas10=10.1.0.105-1
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following package was automatically installed and is no longer required:
  cuda-license-10-2
Use 'apt autoremove' to remove it.
The following packages will be DOWNGRADED:
  libcublas10
0 upgraded, 0 newly installed, 1 downgraded, 0 to remove and 257 not upgraded.
Need to get 42.4 MB of archives.
After this operation, 17.6 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64  libcublas10 10.1.0.105-1 [42.4 MB]
Fetched 42.4 MB in 1s (34.1 MB/s)       
debconf: unable to initialize frontend: Dialog
debconf: (No usable dialog-like program is installed, so the dialog based frontend cannot be used. at /usr/share/perl5/Debconf/FrontEnd/Dialog.pm line 76, <> line 1.)
debconf: falling back to frontend: Readline
dpkg: warning: downgrading libcublas10 from 10.2.2.89-1 to 10.1.0.105-1
(Reading database ... 23030 files and directories currently installed.)
Preparing to unpack .../libcublas10_10.1.0.105-1_amd64.deb ...
Unpacking libcublas10 (10.1.0.105-1) over (10.2.2.89-1) ...
Setting up libcublas10 (10.1.0.105-1) ...
Processing triggers for libc-bin (2.29-0ubuntu2) ...
```

## FP32 inference for ssd-small
* 
```
//set config for fp32
cd measurements/GeforceRTX2080Ti/ssd-small
rm ./Offline
ln -s ./Offline_fp32 Offline
rm ./SingleStream
ln -s ./SingleStream_fp32 SingleStream
//generete new engine for fp32
make generate_engines RUN_ARGS="--benchmarks=ssd-small --scenarios=SingleStream"
```