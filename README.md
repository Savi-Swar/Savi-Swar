### Savitur Swarup

Penn CS + Wharton '28, co-founder of Bridge AI. I build AI and infrastructure systems from scratch and benchmark them against the real thing.

- **[nanoserve](https://github.com/Savi-Swar/nanoserve)**: LLM inference server from scratch (continuous batching, paged KV cache, Triton kernel, CUDA graphs). **23.7x throughput** on a T4 (24.4 to 578 tok/s); decode kernel **4.5–7.8x faster than PyTorch SDPA**.
- **[sift](https://github.com/Savi-Swar/search-engine)** (search-engine): search engine from the inverted index up, in Rust. BM25 **within 0.3 nDCG@10 of Lucene on all 13 BEIR datasets**; HNSW at **recall@10 0.985, 44k QPS**; 2M-document live demo.
- **[strata](https://github.com/Savi-Swar/storage-engine)** (storage-engine): LSM-tree key-value store in Rust with Raft and MVCC. **Within RocksDB's noise on 5 of 6 YCSB workloads**; **50 h of fault injection** with no snapshot-isolation violations.
- **[tape](https://github.com/Savi-Swar/exchange-engine)** (exchange-engine): sharded C++20 matching engine over gRPC. **20.4M messages/s per shard, p99 208 ns**; killed the Raft leader **1,000 times** with none of 4.07M acknowledged orders lost.

Also: [desk](https://github.com/Savi-Swar/desk) (prediction-market microstructure research) · [prereg](https://github.com/Savi-Swar/prereg) (backtest-honesty primitives) · [eeg-microstate-pipeline](https://github.com/Savi-Swar/eeg-microstate-pipeline)

Site and resume: [saviturswarup.com](https://saviturswarup.com) · live research dashboard: [saviturswarup.com/vig](https://saviturswarup.com/vig)
