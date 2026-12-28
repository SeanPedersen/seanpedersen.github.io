# TieredQ - Beating RaBitQ with Variance-Aware Bit Allocation

While building my own ANN index for [digger.so](https://digger.so/), I was evaluating existing vector quantization algorithms to reduce RAM usage and storage costs. After playing around with [TurboQuant](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/) and [RaBitQ](https://github.com/VectorDB-NTU/RaBitQ-Library) on some text embeddings I had the following idea for a new vector quantization approach:

Why compress all dimensions of a vector uniformly (lowering all dimensions to the same number of bits)? My intuition was that using a custom amount of bits per dimension based on its importance (variance) could improve retrieval performance (with respect to compressed vector data size).

After some experiments my vector quantization technique TieredQ was born. At the same Recall@10, it needs a median of 42% less RAM than RaBitQ and Qdrant's TurboQuant implementation (TQ+) across six datasets. It also answers queries faster than TQ+, while RaBitQ usually builds faster and is faster on single queries.

[TieredQ Github Repo](https://github.com/SeanPedersen/TieredQ)

## How it works

The core algorithm works in four steps.

1. Partition vectors into coarse k-means clusters (manifolds)
2. Learn residual centroids and fit PCA within each manifold
3. Allocate bits per principal component according to variance (0–12 bits)
4. Rotate within equal-precision tiers and scalar-quantize the coordinates

The allocation depends on the PCA eigenvalues and the expected distortion of each bit width. For reconstruction MSE, a dimension with variance $\lambda_j$ and precision $b_j$ contributes approximately $\lambda_j E(b_j)$ to the expected error, where $E$ is the normalized distortion of the scalar quantizer. TieredQ can also weight the eigenvalues by a power to optimize for retrieval quality.

TieredQ exploits the non-uniform eigenvalue spectrum (anisotropic) found in many embeddings. A small number of principal components can account for much of the variance, allowing more bits to be spent on those directions and fewer on the tail. Another advantage of TieredQ it supports a granular bit budget and not just fixed nominal bit widths like RaBitQ / TurboQuant (1,2,4,8 bit widths). 

### Multi-manifold PCA

One weakness of the original algorithm was datasets with relatively flat eigenvalue spectra. There is little opportunity for variance-aware bit allocation when the variance is distributed evenly across the PCA dimensions.

But a spectrum that looks flat across the whole dataset can hide structure within parts of it. Take 128-dimensional vectors in four equally large clusters. Within a cluster, the vectors differ from each other in only 32 directions and are nearly identical in the other 96. Each cluster has a different set of 32.

Now store each vector with 128 bits:

- **One PCA for all vectors:** every direction matters to one of the clusters, so all 128 look equally important and get 1 bit each. For any single vector, 96 of those bits are wasted on directions in which its cluster barely varies. Only 32 bits describe what sets it apart.
- **One PCA per cluster:** the 96 nearly constant directions need no bits, because the cluster's centroid already captures them. All 128 bits go to the 32 directions that vary, 4 bits each.

Both use 128 bits, but the second stores the useful directions with 16 levels instead of 2. Real data is less clear-cut, but the same principle applies.

The multi-manifold extension of TieredQ exploits exactly this property. A manifold here is a k-means cluster with its own independently trained residual PCA quantizer.

1. Partition the training vectors into $M$ coarse k-means clusters.
2. Train a complete TieredQ codec within each cluster, including its own residual centroids, PCA basis, variance-aware bit allocation and quantization statistics.
3. Assign each vector to its nearest coarse cluster and encode it with that cluster's codec using the configured bit budget.

This gives TieredQ a piecewise-linear approximation of the embedding space. Locally concentrated variance becomes available to the bit allocator even when the global residual covariance has a flat spectrum.

The manifold ID and local residual centroid ID fit into the existing one-byte centroid field. For example, four manifolds with 64 residual centroids each use all 256 possible identifiers. The additional PCA bases and quantizer parameters are shared model state amortized across the dataset.

At search time, queries are projected into the relevant local bases, and the compressed vectors are scored using the same SIMD lookup-based scanning kernels. In IVF, each inverted list is assigned to the manifold nearest its centroid, so query preparation is needed only for manifolds whose lists are probed. Scores from different manifolds are mapped to a common metric scale before merging the results.

#### Automatic selection of the number of manifolds

TieredQ automatically considers $M$ in the set of 2, 4 and 8. It first selects the largest candidate that satisfies a training-sample requirement of at least 1,024 vectors per manifold and an estimated additional shared model RAM budget of 2.5 bytes per dataset vector. Automatic selection also requires at least 32,768 estimated dataset vectors.

It then estimates the rate-distortion gain on a sample of up to 2,048 vectors. It learns a shared set of 32 residual centroids, groups them into $M$ manifolds and computes the covariance eigenvalues of the same residuals globally and within each group. The approximate distortion at bit budget $B$ is

$$
D(\lambda,B) = \sum_j \lambda_j 4^{-b_j}, \quad \sum_j b_j \leq B.
$$

The bits are allocated greedily for this estimate. If the population-weighted local distortion is at least 12% lower than the global distortion, TieredQ trains the multi-manifold model. Otherwise it falls back to one global residual PCA basis. Using the same residual centroids in both estimates helps isolate the gain from local PCA.

This also handles genuinely isotropic datasets, where partitioning may offer little improvement. The current automatic selector evaluates only the largest affordable candidate. The manifold count can also be explicitly set from 1 to 16 (`manifolds=0` is automatic).

[Multi-manifold implementation](https://github.com/SeanPedersen/TieredQ/blob/f792517af77c0e114f2b229ef2b61cb4e5e83def/src/tieredq_manifolds.cpp)

## Benchmark

I compared TieredQ with the official RaBitQ library and Qdrant TQ+ on six datasets. Every method scans all compressed vectors for the top 10, without an ANN index or FP32 reranking, and recall is measured against exact FP32 neighbors. TieredQ runs with its default settings.

| Dataset | Dimensions | Base vectors | Metric |
| --- | ---: | ---: | --- |
| SIFT1M | 128 | 1,000,000 | L2 |
| GloVe-200 | 200 | 1,000,000 | Cosine |
| Landmark-Nomic-768 | 768 | 760,757 | Cosine |
| Gemini-768 | 768 | 99,000 | Cosine |
| OpenAI-1536 | 1,536 | 999,000 | Cosine |
| MS MARCO (Cohere) | 1,024 | 1,000,000 | Cosine |

Each dataset uses 1,000 queries; MS MARCO uses real dev questions, while Gemini uses held-out document vectors.

### Recall at a given index size

[![Recall@10 versus index size in bits per original dimension for TieredQ, RaBitQ and Qdrant TQ+ across six datasets](/images/tieredq-recall-storage.png)](/images/tieredq-recall-storage.png)

Size covers the complete saved index, including metadata and shared model state. The dotted line marks 0.95 recall. TieredQ points are means over three seeds; RaBitQ and TQ+ use one seed.

### RAM at matched recall

For each RaBitQ and TQ+ configuration (1, 2 and 4 bits per dimension), I built a TieredQ index with the same Recall@10. **TieredQ needed less RAM in all 36 comparisons: 8–64% less, with a median of 42%.** Savings at 1 / 2 / 4 bits:

| Dataset | vs RaBitQ | vs Qdrant TQ+ |
| --- | ---: | ---: |
| SIFT1M | 63 / 64 / 50% | 63 / 54 / 45% |
| Landmark-Nomic-768 | 57 / 60 / 48% | 63 / 61 / 47% |
| MS MARCO (Cohere) | 41 / 46 / 43% | 41 / 44 / 38% |
| OpenAI-1536 | 38 / 42 / 37% | 43 / 41 / 31% |
| Gemini-768 | 35 / 41 / 37% | 38 / 43 / 35% |
| GloVe-200 | 34 / 32 / 25% | 23 / 15 / 8% |

Disk savings are nearly identical. Recall matches within 0.3 percentage points in 31 of the 36 pairs. The other five, on SIFT and GloVe, differ by 0.6–1.7 points, because one byte per vector changes recall noticeably at low dimensions.

### Speed and build time at matched recall

| Median | vs RaBitQ | vs Qdrant TQ+ |
| --- | ---: | ---: |
| QPS, 1 thread, single queries | 0.62× (faster in 4/18) | 2.1× (faster in 18/18) |
| QPS, 8 threads, batches of 32 | 0.97× (faster in 9/18) | 2.6× (faster in 17/18) |
| Build time | 2.3× as long (faster in 1/18) | 0.73× as long (faster in 12/18) |

RaBitQ's lead is largest at 4 bits, where TieredQ reaches 20–72% of its single-query throughput. Its 1-bit builds are also much faster: 1.4 s against 20.7 s on OpenAI-1536.

Speed was measured on a cloud VM with 8 threads (AMD EPYC 7B12, AVX2). [Raw data and method](https://github.com/SeanPedersen/TieredQ/tree/main/benchmark/results/matched-recall-20261227)

## Limits
- Training and drift: PCA requires representative training data; its allocation can become less suitable as the distribution changes.
- Execution cost: initial compression is more costly; variable bit widths complicate packing and fast distance kernels.
- Objective mismatch: minimizing reconstruction MSE does not always maximize nearest-neighbor recall.
- Dataset dependence: variance-aware allocation offers little benefit when even the local residual spectra are flat. Multiple manifolds also increase model memory, training effort and query projection costs.

## Previous Work

After building TieredQ, I looked into whether variance-aware bit allocation had been explored before and found the following earlier related work.

### Transform Coding

TieredQ belongs to a family of compression techniques called **transform coding**, which has been around for decades. The basic idea is straightforward: transform the data into a representation where information is concentrated in fewer dimensions, then allocate more bits to the dimensions that matter most.

This is closely related to techniques used in JPEG, audio compression, and other signal-processing applications. PCA (also known as the Karhunen–Loève Transform in this context) is a natural choice because it decorrelates dimensions and orders them by variance.

For approximately Gaussian data, allocating bits according to the variance of each transformed dimension is well motivated by classical rate–distortion theory.

### Transform Coding for Nearest Neighbor Search

**Brandt (2010): [Transform Coding for Fast Approximate Nearest Neighbor Search in High Dimensions](https://research.adobe.com/publication/transform-coding-for-fast-approximate-nearest-neighbor-search-in-high-dimensions/)**

Brandt proposed using PCA together with non-uniform bit allocation and scalar quantization to produce compact vector representations for nearest neighbor search.

This is conceptually very close to TieredQ: rather than spending the same number of bits on every dimension, the algorithm allocates more bits to components carrying more information.

**Park et al. (2014): [Optimized Transform Coding for Approximate KNN Search](https://bmva-archive.org.uk/bmvc/2014/papers/paper001/index.html)**

This follow-up work improved transform coding by identifying a weakness in variance-based bit allocation: dimensions with similar variance don't necessarily have the same quantization error.

Instead of relying solely on a theoretical variance model, Optimized Transform Coding (OTC) uses actual quantization distortion to make better allocation decisions. The underlying optimization idea of TieredQ is therefore not new either.

### SAQ: Code Adjustment and Dimension Segmentation

**Li et al. (2025): [SAQ: Pushing the Limits of Vector Quantization through Code Adjustment and Dimension Segmentation](https://arxiv.org/abs/2509.12086)**

SAQ (accepted at SIGMOD) is the closest modern relative of TieredQ, and it also targets RaBitQ. It rests on the same observation: after PCA, a few leading dimensions hold most of the variance, so they should get more bits. The authors report up to 80% lower quantization error and over 80x faster encoding than Extended RaBitQ.

What it shares with TieredQ:
- PCA rotation to concentrate variance in the leading dimensions.
- A total bit quota per vector, spent unevenly: more bits for high-variance dimensions, fewer (or none) for the tail.
- Per-dimension scalar quantization of the PCA-projected values.
- Both exploit anisotropic PCA spectra. With a flat eigenvalue spectrum, SAQ falls back to one segment, which matches its uniform base method (CAQ).

Where it differs:
- **Granularity:** SAQ groups neighboring dimensions into segments, and every dimension in a segment gets the same bits. Segment sizes are multiples of 64 to fit cache lines and SIMD. TieredQ picks bits per dimension (0-12), so its allocation is finer. The SAQ authors note that this coarse step hurts on low-dimensional data like DEEP.
- **Local covariance:** TieredQ's multi-manifold extension learns separate PCA bases and bit allocations within k-means clusters, allowing it to exploit locally concentrated variance in datasets with flat global spectra.
- **Allocation search:** SAQ models the error of a plan (relative error shrinks by about half per extra bit) and finds the best plan with dynamic programming in O(D² · quota), under one second on their datasets. TieredQ uses a greedy search: give the next bit to the dimension where it cuts the expected error most.
- **Encoding:** SAQ quantizes each segment after a random orthonormal rotation (as RaBitQ does), then refines the codes with a coordinate-descent-like step ("code adjustment"). This keeps RaBitQ's accuracy while cutting encoding cost from O(2^B · D log D) to O(D) per vector. TieredQ rotates within its equal-precision tiers and scalar-quantizes the resulting coordinates, optimizing a shared scale for each vector.
- **Search-time tricks:** SAQ has a multi-stage distance estimator. It scores the high-variance segments first and prunes candidates early using distance bounds. It also ships SIMD kernels. TieredQ's query path is simpler (fast flat scan plus fine-tier rescoring).
- **Evaluation:** SAQ measures quantization error and graph-based ANN throughput against LVQ, PCA, PQ-style methods and Extended RaBitQ. My main benchmark is a flat scan against RaBitQ and Qdrant TQ+, so I ran a separate head-to-head with SAQ (see below).

#### TieredQ vs SAQ

In [issue #60](https://github.com/SeanPedersen/TieredQ/issues/60) I built IVF indexes with both on Arxiv-nomic-768 (1.34M rows, 2,048 lists, 32 threads, rows already in RAM):

| bits (SAQ / TieredQ) | SAQ build | TieredQ build | recall@100 at nprobe 256 (SAQ / TieredQ) |
| --- | ---: | ---: | --- |
| 1 / 1.25 | 44.7 s | 17.7 s | 0.849 / 0.912 |
| 2 / 2 | 42.2 s | 19.5 s | 0.951 / 0.951 |
| 2 / 2.5 | 42.2 s | 21.5 s | 0.951 / 0.969 |
| 3 / 3 | 42.1 s | 22.8 s | 0.976 / 0.976 |
| 4 / 4 | 47.0 s | 27.0 s | 0.985 / 0.983 |

TieredQ builds 1.7-2.5x faster. Assignment costs the same (about 3.7 s). The gap is encoding: SAQ's construct step takes 29-34 s, longer than TieredQ's whole build at every bit width. At equal bits, recall ties at 2 and 3 bits and SAQ is 0.002 ahead at 4 bits. At the lower budgets TieredQ reaches more recall with less RAM than SAQ's width (rows 1/1.25 and 2/2.5). This is one dataset and one index type, so it shows a trend, not a general ranking.

### How TieredQ Differs from RaBitQ & TurboQuant

The biggest difference from **RaBitQ and TurboQuant** is that TieredQ explicitly learns where the dataset's information is concentrated and distributes its bit budget accordingly.

RaBitQ relies on randomized rotation and binary quantization, while TurboQuant uses randomized rotation and scalar quantization together with techniques for controlling inner-product estimation error. Both emphasize theoretical guarantees and efficient, broadly applicable quantization.

TieredQ instead makes a different tradeoff: **spend more effort learning the structure of the dataset to make better use of every stored bit.**

Compared with earlier transform coding methods, TieredQ is less a fundamentally new algorithm and more a modern optimized implementation of an established idea, evaluated against a new generation of ANN quantizers and embedding distributions.

## Conclusion

Modern embeddings can have highly non-uniform variance distributions, either globally or within local regions of the embedding space. TieredQ learns where that variance is concentrated and allocates its bit budget accordingly. Multi-manifold PCA extends this approach to datasets whose global eigenvalue spectra hide their local structure.

**On these six datasets, TieredQ needs 8–64% less RAM than RaBitQ and Qdrant TQ+ at the same recall, with a median of 42%.**

That doesn't mean TieredQ is universally better. PCA requires dataset-specific training and the learned transform introduces additional costs. So TieredQ is a good choice in RAM limited use cases.

## References
- https://github.com/SeanPedersen/TieredQ
- [TurboQuant: Online Vector Quantization with Near-optimal Distortion Rate](https://arxiv.org/abs/2504.19874)
  - https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/
  - [Qdrant TurboQuant ref](https://github.com/IvanPleshkov/turboquant-qdrant-showcase) and Qdrant prod ref
  - https://ivanpleshkov.dev/blog/turboquant/
- [RaBitQ: Quantizing High-Dimensional Vectors with a Theoretical Error Bound for Approximate Nearest Neighbor Search](https://arxiv.org/abs/2405.12497)
- https://github.com/VectorDB-NTU/RaBitQ-Library
- https://github.com/RyanCodrai/turbovec
- [Some RaBitQ vs TurboQuant drama](https://dev.to/gaoj0017/turboquant-and-rabitq-what-the-public-story-gets-wrong-1i00)
- https://github.com/VectorDB-NTU/rabitq-turboquant-comparison/
- [SAQ: Pushing the Limits of Vector Quantization through Code Adjustment and Dimension Segmentation](https://arxiv.org/abs/2509.12086) ([code](https://github.com/howarlii/saq/))
- [Quantization Beyond Uniform Bit Allocation](https://arxiv.org/abs/2608.19388)

#ML #coding #math
