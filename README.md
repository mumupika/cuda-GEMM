# Optimising GEMM

This is a simple project for optimising the gemm with comparison to CUBLAS and CUTLASS. (Learning...)

## References:

[SIBOEHM: How to Optimize a CUDA Matmul Kernel for cuBLAS-like Performance: a Worklog](https://siboehm.com/articles/22/CUDA-MMM)

[HAMZA: Worklog: Optimising GEMM on NVIDIA H100 for cuBLAS-like Performance (WIP)](https://hamzaelshafie.bearblog.dev/worklog-optimising-gemm-on-nvidia-h100-for-cublas-like-performance-wip/)

## License:

Personal usage only.

## Experiment Result

```txt
============================= Properties =============================
Device: NVIDIA A10
Total global memory: 23684841472 Bytes
Total Constant memory: 65536 Bytes
Shared mem per Block: 49152 Bytes
Regs per block: 65536
WarpSize: 32
maxThreadsPerBlock: 1024
maxThreadsDim: (1024, 1024, 64)
maxGridSize: (2147483647, 65535, 65535)
maxBlocksPerSM: 16
SharedMemPerSM: 102400
RegsPerSM: 65536
maxThreadsPerSM: 1536
max Concurrent kers: 1
async engine cnt: 2
=====================================================================

M = 20480, K = 8192, N = 2048
cublas average elapsed time: 35.517955 ms, Calculate capability: 19347.813438 GFlops/s.
cutlass average elapsed time: 41.657942 ms, Calculate capability: 16496.128495 GFlops/s.

kernel 1 average elapsed time: 2929.493140 ms, Calculate capability: 234.578043 GFlops/s.
kernel 2 average elapsed time: 471.292160 ms, Calculate capability: 1458.107785 GFlops/s.
kernel 3 average elapsed time: 504.777737 ms, Calculate capability: 1361.380894 GFlops/s.
kernel 4 average elapsed time: 455.874142 ms, Calculate capability: 1507.422122 GFlops/s.
kernel 5 average elapsed time: 489.643185 ms, Calculate capability: 1403.460291 GFlops/s.
kernel 6 average elapsed time: 132.987920 ms, Calculate capability: 5167.347300 GFlops/s.
kernel 7 average elapsed time: 87.626926 ms, Calculate capability: 7842.278640 GFlops/s.
kernel 8 average elapsed time: 64.162502 ms, Calculate capability: 10710.224056 GFlops/s.
kernel 9 average elapsed time: 57.930896 ms, Calculate capability: 11862.318984 GFlops/s.
kernel 10 average elapsed time: 50.098772 ms, Calculate capability: 13716.798726 GFlops/s.
kernel 11 average elapsed time: 57.693808 ms, Calculate capability: 11911.066141 GFlops/s.
```

## Roadmaps

✅ Improved
❌ Degrade

- [x] Kernel 1: naive sgemm kernel (baseline)
- [x] Kernel 2: gmem coalesced ✅
- [x] Kernel 3: one dim gmem coalesced ✅
- [x] Kernel 4: static 2-dim smem using ❌
- [x] Kernel 5: dynamic 1-dim smem using ❌
- [x] Kernel 6: increase arithmetic intensity ✅
- [x] Kernel 7: padding smem + arithmetic intensity to avoid bank conflict ✅
- [x] kernel 8: vectorised loading. ✅
- [x] Kernel 9: single warp tiling. ✅
- [x] Kernel 10: single warp tiling + swizzle with XOR macro. ✅
- [x] Kernel 11: Double Buffer Optimization. ❌
