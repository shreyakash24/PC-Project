# CUDA-Accelerated Database Query Engine

A CUDA-accelerated analytical query engine combining binary search-based indexing, parallel GPU processing, and hybrid CPU-GPU execution to accelerate database operations on large transaction datasets.

The project is evaluated using the **PaySim financial transaction dataset containing 6,362,620 records**, with CPU, CUDA, hybrid execution, and SQLite implementations.

## Key Features

- GPU-accelerated Selection, COUNT, SUM, MIN, MAX, and GROUP BY operations.
- Binary search-based index lookup for efficient identification of qualifying data ranges.
- Hybrid CPU-GPU query execution combining CPU-side indexing and GPU-parallel processing.
- SQLite integration through custom User-Defined Functions (UDFs).
- Performance comparison against sequential CPU and SQLite query execution.

## Features & Optimizations

### 1. GPU-Accelerated Query Processing
- Implemented custom CUDA kernels for Selection, COUNT, SUM, MIN, MAX, and GROUP BY.
- Uses data-parallel execution, assigning transaction processing work across CUDA threads.
- Supports category-based filtering and amount-threshold predicates.

### 2. Binary Search-Based Indexing
- Constructs an amount-sorted index for efficient range identification.
- Uses CPU-side binary search and enables the GPU to process only the qualifying range when selective queries benefit from indexed execution.

### 3. Hybrid CPU-GPU Execution
- Combines CPU-side index lookup and query planning with GPU-parallel query execution.
- Uses a selectivity-based strategy to choose between indexed range scans and full GPU scans.
- Performs CPU-side combination of partial aggregation results where required.

### 4. Parallel Aggregation Optimizations
- **Shared-Memory Tree Reduction:** Uses block-level tree reductions for COUNT, SUM, MIN, and MAX to combine thread-level partial results.
- **Warp Shuffle Reduction:** Uses CUDA warp shuffle primitives (`__shfl_down_sync`) to combine thread-local GROUP BY results within each warp.
- **Thread-Local Accumulation:** Maintains local category sums and counts to reduce the frequency of global atomic operations.
- **Atomic Aggregation:** Uses 64-bit `atomicAdd` operations to accumulate warp-level results into global category totals.

### 5. CUDA Execution and Memory Optimizations
- **Grid-Stride Loops:** Allows each CUDA thread to process multiple transactions, supporting datasets larger than the total number of launched threads.
- **Loop Unrolling:** Uses `#pragma unroll` to encourage compiler optimization of fixed-size category loops.
- **Device Data Reuse:** Keeps transaction data and the sorted index in GPU memory across repeated queries to avoid repeated initial data transfers.

### 6. SQLite Integration
- Registers custom SQLite User-Defined Functions (UDFs) to invoke GPU-backed analytical operations.
- Enables SQL queries to access CUDA-accelerated aggregation functionality.
- Compares GPU-backed query execution against regular SQLite execution and indexed SQLite execution.

## Performance Evaluation

The engine was evaluated on **6,362,620 PaySim transactions**.

### CPU vs CUDA vs Hybrid Execution

| Operation | CPU (ms) | CUDA (ms) | Hybrid (ms) |
|---|---:|---:|---:|
| Selection | 65.580 | 0.356 | 0.108 |
| COUNT | 33.848 | 0.780 | 0.227 |
| SUM | 35.813 | 0.854 | 0.256 |
| MIN | 44.654 | 0.717 | 0.226 |
| MAX | 42.101 | 0.764 | 0.253 |
| GROUP BY | 117.432 | 1.876 | 1.951 |
| **Total** | **339.427** | **5.347** | **3.021** |

**Overall speedup:** 112.4× for hybrid execution compared with the sequential CPU baseline.

All six operations produced results matching the CPU implementation.

### SQLite vs GPU-Backed SQLite Execution

| Query | SQLite (No Index) (ms) | SQLite (Indexed) (ms) | GPU (ms) |
|---|---:|---:|---:|
| Filtered SUM | 333.02 | 58.29 | 0.37 |
| GROUP BY SUM | 2630.13 | 615.89 | 2.19 |

Both GPU-backed queries produced matching results.

### Benchmark Notes
- Part A timings represent warm-query execution.
- Initial host-to-device data transfer and one-time index construction are excluded from the reported execution timings.
- The benchmark uses `clock()` for timing; wall-clock validation using `std::chrono::steady_clock` is a planned improvement.
- Reported speedups should therefore be interpreted in the context of the benchmark methodology rather than as end-to-end application speedups.

## Technologies Used

- **Languages:** C++, CUDA C++
- **GPU Programming:** CUDA Runtime API, CUDA Kernels, Shared Memory, Warp Shuffle, Atomic Operations
- **Database:** SQLite
- **Dataset:** PaySim Financial Transaction Dataset
