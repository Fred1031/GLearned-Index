# G-Learned Index: Enabling Efficient Learned Index on GPU

This repository contains the implementation of **G-Learned Index**, a GPU-based learned index, described in:

> Jiesong Liu, Feng Zhang, Lv Lu, Chang Qi, Xiaoguang Guo, Dong Deng, Guoliang Li, Huanchen Zhang, Jidong Zhai, Hechen Zhang, Yuxing Chen, Anqun Pan, and Xiaoyong Du.
> **G-Learned Index: Enabling Efficient Learned Index on GPU.**
> *IEEE Transactions on Parallel and Distributed Systems*, 35(6):950–967, 2024.
> [doi:10.1109/TPDS.2024.3381214](https://doi.org/10.1109/TPDS.2024.3381214)

## Overview

Learned indexes such as RMI and the PGM-index replace traditional index structures with models that map keys to their positions in a sorted array. G-Learned Index brings the learned index to the GPU with three techniques:

- a fine-grained, synchronization-free scheme for processing batches of queries with low branch divergence;
- a succinct heterogeneous model layout with a lock-step execution pattern;
- placement of the index structures across the GPU memory hierarchy to make full use of memory bandwidth.

Multidimensional keys are supported through Z-order (Morton) encoding.

## Requirements

- An NVIDIA GPU and the CUDA Toolkit (`nvcc`). The experiments in the paper use an NVIDIA GeForce RTX 2080 Ti with an Intel i9-9900K CPU.
- A C++17 compiler with OpenMP.

## Build and run

```shell
cd src
nvcc g-learned.cu -std=c++17 -O3 -I../include -Xcompiler -fopenmp -o g-learned
./g-learned
```

`g-learned` builds a G-Learned Index over a set of two-dimensional keys (mapped to one dimension with Z-order encoding), copies the model to the GPU, answers a batch of point queries there, and prints the query throughput and latency, including CPU–GPU transfer time.

Input files are read from the working directory:

| File | Content |
|---|---|
| `random_1e7.in` | the keys: one point `x y` per line, 10 M lines, coordinates in `[0, 32768)` |
| `query_1e7.in` | the query points, same format (included) |

A key file of the expected size can be generated with:

```shell
python3 -c "import random; print('\n'.join(f'{random.randrange(32768)} {random.randrange(32768)}' for _ in range(10**7)))" > random_1e7.in
```

Smaller inputs are included in `src/` and `data/` (`random_1e5.in`, `query_1e5.in`, `1e6.in`, `random_1e6.in`); set `SIZE` and the file names in `g-learned.cu` accordingly.

## Parameters

The parameters studied in the evaluation (Section VI) are constants in `src/g-learned.cu`:

| Name | Meaning | Default | Paper |
|---|---|---|---|
| `SIZE` | number of keys | 1e7 | dataset size (0.1 M to 100 M) |
| `epsilon` | PGM error bound, the space–time trade-off | 128 | Fig. 10 |
| `batch_size` | number of queries per GPU batch | 2^22 | Fig. 9 |

## Datasets

The paper uses four real-world datasets (Books, Facebook, OSM cell IDs, and a string dictionary) and four synthetic datasets of 0.1 M to 100 M keys. The real-world datasets are available from the [SOSD benchmark](https://github.com/learnedsystems/SOSD).

## Repository layout

```
src/            G-Learned Index (g-learned.cu), timer and utilities, sample key and query files
include/pgm/    PGM-index headers used for model construction on the CPU
data/           small synthetic key sets
```

## Third-party code

`include/pgm/` contains headers from the following projects. Each file keeps its original license notice.

- [PGM-index](https://github.com/gvinciguerra/PGM-index) by Giorgio Vinciguerra, Apache License 2.0
- [sdsl-lite](https://github.com/xxsds/sdsl-lite), BSD 3-Clause License
- [morton-nd](https://github.com/kevinhartman/morton-nd) by Kevin Hartman, MIT License

## Citation

```bibtex
@article{liu2024glearned,
  author  = {Liu, Jiesong and Zhang, Feng and Lu, Lv and Qi, Chang and Guo, Xiaoguang and Deng, Dong and Li, Guoliang and Zhang, Huanchen and Zhai, Jidong and Zhang, Hechen and Chen, Yuxing and Pan, Anqun and Du, Xiaoyong},
  title   = {G-Learned Index: Enabling Efficient Learned Index on {GPU}},
  journal = {IEEE Transactions on Parallel and Distributed Systems},
  volume  = {35},
  number  = {6},
  pages   = {950--967},
  year    = {2024},
  doi     = {10.1109/TPDS.2024.3381214}
}
```

## License

This repository is released under the Apache License 2.0 (see `LICENSE`). The third-party headers in `include/pgm/` keep their own licenses.
