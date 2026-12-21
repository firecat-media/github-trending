# Fire-Flyer File System (3FS)

[ ](LICENSE)
[ ](docs/3fs_paper.pdf)

> [!NOTE]
> Compared with `main`, this `vnext` branch adds **erasure coding (EC)** support and a dedicated **[KVCache client](src/client/kvcache/lib/README.md)**. Whereas KVCache was previously stored as regular files, the new client accesses the storage service directly via its chunk API.

The Fire-Flyer File System (3FS) is a high-performance distributed file system designed to address the challenges of AI training and inference workloads. It leverages modern SSDs and RDMA networks to provide a shared storage layer that simplifies development of distributed applications. Key features and benefits of 3FS include:

- Performance and Usability
  - **Disaggregated Architecture**: Combines the throughput of thousands of SSDs and the network bandwidth of hundreds of storage nodes, enabling applications to access storage resources in a locality-oblivious manner.
  - **Strong Consistency**: Implements Chain Replication with Apportioned Queries (CRAQ) for strong consistency, making application code simple and easy to reason about.
  - **File Interfaces**: Develops stateless metadata services backed by a transactional key-value store (e.g., FoundationDB). The file interface is well known and used everywhere. There is no need to learn a new storage API.
  - **High-Performance I/O Interfaces**: Provides FUSE and USRBIO (user-space ring-based I/O) interfaces, as well as native filesystem and blob clients for applications that need direct access without a FUSE mount.

- Diverse Workloads
  - **Data Preparation**: Organizes outputs of data analytics pipelines into hierarchical directory structures and manages a large volume of intermediate outputs efficiently.
  - **Dataloaders**: Eliminates the need for prefetching or shuffling datasets by enabling random access to training samples across compute nodes.
  - **Checkpointing**: Supports high-throughput parallel checkpointing for large-scale training.
  - **KVCache for Inference**: Provides a cost-effective alternative to DRAM-based caching, offering high throughput and significantly larger capacity.

## Documentation

* [3FS Paper (PDF)](docs/3fs_paper.pdf)
* [Native Filesystem Client](src/client/fs/README.md)
* [Python USRBIO and FUSE I/O Bindings](src/lib/py/README.md)
* [KVCache Client SDK](src/client/kvcache/lib/README.md)
* [Blob KV Client](src/client/blob_kv/README.md)
* [Chunk Engine](src/storage/chunk_engine/README.md)
* [WebUI](src/client/hf3fs-webui/README.md)
* [Trash CLI](src/client/trash_cli/README.md) and [hf3fs_cli Utilities](hf3fs_utils/README.md)
* [Data Placement](deploy/data_placement/README.md)
* [Running 3FS Containers](docker/README.md)

Additional component documentation can be found under `src/`.

## Performance

### 1. Cluster-scale bandwidth

The following figure shows the cluster-wide read and write bandwidth over one day on a 240-node production 3FS cluster while post-training and evaluation jobs run concurrently.
