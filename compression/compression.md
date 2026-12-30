# Data encoding and compression improvements

*Some sections improved with help of ChatGpt

## 1. Introduction

how compression helps [2,3,9,4]

Encoding and compression are widely used in IT and financial systems, their use cases include:

* reduce storage
* faster queries
* better cache utilization
* cheaper data movement
* CPU vs I/O trade-off
* improved latency

Commonly seen compression algorithms include: zstd, zlib, snappy, gzip, lz4, combined with row and column based enocding (like RLE, Gorilla, FOR), they can greately reduce size of the data.[13], and zstd are introduced by FB in 2016 [2]

compression ratio, compress and decompress speed are 3 metrics used to evaluate compression, and there are trade-offs for 3 metrics. Some of them with good compression ratio but lower compress and decompress speed, some with good speed but lower compression ratio. we can either priorities one other the other, or find a Pareto front of the solution.

lossless vs lossy compression [9], here we care about only lossless compression.
some datasets used to evaluate [20, 21] like NYSE TAQ data, Silesia corpus etc. some work has also been done on Benchmarks [6].  

As mentioned in literatures, compression effect depends on data types, distribution, use cases etc. In IT systems, data according to access pattern, can be divided into  tiers.

financial data properties, floating, timeseries, different data types, latency and storage Requirements varies. [A5] on low latency, huge data amount, Accuracy on data and timing etc.

## 2. The problem we want to solve

We currenlty use json for most of our encoding, and gzip to compression some data with big total size of single message in local cache, kafka, and Redis.

We are facing problems like out-of-memory on some modules, high CPU usage, longer latency, move big amount of data to and from cloud, some improvements complicated system etc.

There is a proposal suggested that we should switch to zstd [1, 2], however, it depends largely on experience and intuition, without enough formal experiments and analysis on real data.

we are looking for a more systematic approcach, and make sure use the correct tools at the right place, bring real measureable improvements, without introducing problem and side effects.

## 3. System design
### 3.1 Methodology

This section enhanced and improved with help from ChatGpt.

We should follow a systematic, measurement-driven approach to improve encoding and compression, rather than choosing algorithms based on intuition or isolated benchmark results.

1. **Define requirements and goals**
   - Identify the primary objectives: reduce storage and memory usage, CPU consumption, network traffic, or end-to-end latency.
   - Classify services by workload: latency-sensitive, throughput-sensitive, storage-sensitive, or query-intensive.
   - Define measurable success criteria and constraints, including compatibility and data accuracy.

2. **Establish the baseline and identify gaps**
   - Measure the current implementation across representative workloads.
   - Record compression ratio, compression/decompression throughput, CPU and memory usage, and end-to-end latency.
   - Identify bottlenecks and quantify the potential improvements.

3. **Analyze data and system characteristics**
   - Examine data types, distributions, cardinality, ordering, and temporal patterns.
   - Understand access patterns and data lifecycle (hot, warm, and cold tiers).
   - Review existing infrastructure, serialization formats, storage engines, dependencies, and data-transfer paths.

4. **Design candidate solutions**
   - Select appropriate serialization formats, encoding techniques, and general-purpose compression algorithms.
   - Consider combining lightweight, type-aware encoding with general-purpose compression.
   - Evaluate trade-offs between compression ratio, CPU cost, latency, and implementation complexity.

5. **Benchmark and validate**
   - Test candidates using representative production data and realistic workloads.
   - Compare results against the baseline, including end-to-end system impact rather than codec performance alone.
   - Check correctness, compatibility, scalability, and resource usage.

6. **Roll out and iterate**
   - Introduce changes incrementally, with monitoring and rollback mechanisms.
   - Validate improvements in production and revisit decisions as workloads evolve.

### 3.2 What factors should influence our decisions?

   When evaluating encoding and compression solutions, we should consider the following factors. No single algorithm is optimal for every workload; the choice depends on data characteristics, system requirements, and the trade-offs involved.

   1. **Use cases and requirements [2, 14]**

      Identify whether the primary goal is lower latency, higher throughput, reduced storage, or lower network bandwidth. Different use cases may require different solutions.

   2. **Performance trade-offs [2, 8, 14, 19]**

      The three key compression metrics are:
      - Compression ratio
      - Compression speed
      - Decompression speed

      These metrics often compete with each other. We should evaluate candidate solutions using a Pareto-front approach rather than optimizing a single metric in isolation.

   3. **Data characteristics [4, 5, 9]**

      Compression efficiency depends heavily on data types, value distributions, cardinality, ordering, and repetition. For example, dictionary encoding works well with low-cardinality data but may perform poorly on high-entropy data.

   4. **Encoding and compression combinations [8, 9]**

      Consider combining type-aware encoding techniques with general-purpose compression. Different combinations may produce significantly different results. Multiple algorithms can coexist in the same system, selected according to data properties and use cases.

   5. **Storage layout and access patterns [9, 13, 14]**

      Row-based and column-based storage have different compression characteristics. We should also consider data lifecycle and access frequency, including hot, warm, and cold data.

   6. **System-level impact [2, 22]**

      Compression must be evaluated beyond codec performance. Consider its impact on CPU and memory consumption, end-to-end latency, throughput, scalability, and operational complexity.

   7. **Benchmarking and validation [3, 8, 14]**

      Experiments should use representative datasets and realistic workloads. Results from other companies, such as Uber, eBay, ClickHouse, and KX, provide useful references, but their conclusions should be validated against our own systems.

   8. **Potential drawbacks and best practices [4, 9]**

      Compression can backfire when codec CPU costs exceed the I/O savings. Avoid applying algorithms to unsuitable data, and account for compatibility, maintainability, and recovery requirements.

### 3.3 Service categories

Depends on 3 metrics of compression, services are divided into 3 categories below, and use different strategies:

* latency sensitive
* storage sensitive
* reading or writing intensive

### 3.4 Data properties

Why we care about data properties, since different data types should have different encoding and compression, as mentioned in clickeHouse post. [9]

data properties should be considered:

* Floating number
* Integer, enum,
* Timeseries
* Text
* Cardinality
* Sorted or not

### 3.5 Storage Layout

Storage layout has a significant impact on compression efficiency, query performance, and resource utilization. The two common approaches are row-oriented and column-oriented storage [9, 10].

**1. Row-oriented storage**

- Stores all fields of a record together.
- Suitable for workloads that frequently read or write complete records, such as individual market-data messages and transactional operations.
- Different data types are mixed together, which generally limits the effectiveness of type-aware compression.
- Commonly used in relational databases and message-oriented storage systems.

**2. Column-oriented storage**

- Stores values from the same column together.
- Particularly suitable for analytical workloads that scan large datasets but access only a subset of columns.
- Similar values are grouped together, making techniques such as dictionary encoding, RLE, delta encoding, and bit-packing more effective.
- Common formats include Apache Parquet and ORC [16, 18]. Apache Arrow provides a columnar in-memory representation [17].

**3. Considerations for financial data**

Financial systems often need both layouts, depending on the workload:

- Real-time market-data processing: row-oriented representation is often more suitable when complete messages are processed together and low latency is important.
- Historical market-data storage and backtesting: column-oriented storage can be more efficient when querying selected fields across large numbers of records.
- Mixed workloads: consider separating the ingestion format from the analytical storage format, converting data into a columnar layout when appropriate.

The choice should be based on actual access patterns, compression efficiency, query performance, and conversion overhead—not compression ratio alone [9, 23, 25].

### 3.6 Data access patterns

* Data Tiers
* Reading instensive, write intensive
* Latency or storage sensitive or hot / cold data

accordinng to use patterns of data, usually we have latency or storage sensitive use cases, or mix of both. it also be called hot / cold.

KX suggested 3 data tiers [13]

> 1. Hot tier: Compression should not be used when the maximum ingestion rate and the fastest queries are required. This tier should also be on fast storage, typically storing up to a month’s worth of data.
> 2. Second tier: Use compression for less frequently queried data. Choose snappy or lz4 for improved query speed, or zstd for high compression ratios.
> 3. Cold tier: Utilize compression for infrequently accessed data, typically stored on less expensive and slower storage. Consider recompressing data with zstd to save storage space.

Actually we can extend this even further, like from CPU caches to S3 cloud storage, traffic corss datacenters etc.[26]

### 3.7 Encoing + Comparession

There are Row-based encoding and Column Based.
former include Protobuf, Thrift, Avro, and latter include RLE, FOR, Gorilla etc.

There are basicly 2 stages for the optimization, encoding and compression, as mentioned in clickeHouse posts:

> Column-based compression works in two stages. An encoding (dictionary, run-length, delta, Gorilla, frame-of-reference) rewrites the column into a compact form that exploits its type and distribution. A general-purpose codec (LZ4, ZSTD, Snappy) then squeezes the residual bytes. Both stages are needed: encodings know patterns codecs cannot see, and codecs catch entropy encodings leave behind.

> The encoding layer is type-aware. It knows that timestamps are likely monotonic, that boolean columns have two values, that an HTTP-status column probably has fewer than ten distinct values across a billion rows. The codec layer is type-blind: it sees a byte stream and looks for repetition. Stacking them compounds the ratio. A timestamp column might shrink 10× under delta-of-delta encoding, then a further 2× under LZ4, yielding 20× overall with each stage handling redundancy the other cannot see. [9]

This can also be see from Uber's post about testing performance of this 2 stages combinations[8].

## 4. Ecoding formats and Compression Algorithms
### 4.1 Row based encoding

Row-based encoding are typically include Protobuf, Thrift, Avro, they are focused on serialize structured data, for examples, below json

```
{
"userName": "Martin",
"favoriteNumber": 1337,
"interests": ["daydreaming", "hacking"]
}
```

will be like below in thrift:

![](./thrift.png)

these techniques can transfer data from text to binary, also reduce the size of data, but not as optimal as column based encodings.[9, 25], as mentioned by ClickHouse:

> Row-oriented databases like PostgreSQL, MySQL, and SQL Server group rows into fixed-size pages on disk. Compression happens at the page level. Each page is a block of mixed integers, strings, dates, and floats, and a general-purpose codec applied to that mix finds limited redundancy because adjacent bytes have nothing in common.

![](https://clickhouse.com/uploads/eng_resource_0_datacompression_7b602f8519.png)

### 4.2 Column based encoding formats

as mentioned in multiple places, include:

Floating point

* Gorilla
* Chimp
* Patas
* ALP

Integers

* Run-length encoding (RLE)
* Delta and delta-of-delta encoding
* Frame-of-reference (FOR) and bit-packing

Other:

* Dictionary, FSST

How to apply to different data in finance

| Column | Techniques worth testing |
|----|----|
| Timestamp	| Delta, DoubleDelta, FOR, Bit Packing |
| Instrument ID| Dictionary, FOR, Bit Packing|
| Exchange | 	Dictionary, RLE|
| Price	| Floating numbers, use ALP, Chimp, Patas|
| Quantity | 	FOR, Delta, Bit Packing|
| Order type | 	Dictionary, RLE|
| Sequence number | Delta, FOR, Bit Packing|

### 4.3 General-purpose Compression algorithms

General-purpose compression has no idea how the data looks like, they are data type agnostic.

> General-purpose codecs are the second stage. They compress the byte stream produced by the encoding layer. [9]

Compression algorithms are also categorized as lossy or lossless, here we interested in lossless algorithms only.

Frequently used compression algorithms and their use cases as below:

| Algorithm	| Main technique	| Typical use cases |
|----|----|----|
| DEFLATE	| LZ77 + Huffman	| ZIP, gzip, PNG |
| LZ4	| LZ77-family matching	| High-speed databases, caches |
| Snappy	| LZ77-family matching	| Hadoop, Kafka, distributed systems |
| Zstandard (Zstd)	| Dictionary matching + entropy coding	| Databases, logs, network transfer |
| Brotli	| LZ77 + context modeling + Huffman	| Web content compression |
| LZMA / LZMA2	| LZ77 + range coding	| 7-Zip, software distribution |
| XZ	| LZMA2	| Linux packages, archival |
| Bzip2	| Burrows-Wheeler transform + Huffman	| File compression, archival |
| LZO	| LZ-family matching	| Embedded and real-time systems |
| LZFSE	| LZ-based + entropy coding	| Apple platforms |
| Zlib	| DEFLATE implementation/library	| Applications and network protocols |
| Gzip	| DEFLATE file format	| HTTP, logs, backups |

##### 4.3.1 matrices and their use cases

Compression Algorithms are measured with 3 metrics:

* compression ratio
* compress Speed
* decompress speed

| Algorithm	| Compression ratio	| Compression speed	| Decompression speed	| Memory usage |
|----|----|----|----|----|
| LZ4	| Low–medium	| Very high	| Very high	| Low |
| Snappy	| Low–medium	| Very high	| Very high	| Low |
| Zstd	| Medium–high	| High at low levels	| Very high	| Moderate |
Gzip	| Medium–high	| Medium–low	| Medium	| Low–moderate |
| Brotli	| High	| Medium–low	| High	| Moderate |
| LZMA	| Very high	| Low	| Medium–high	| High |
| Bzip2	| High	| Low	| Low–medium	| Moderate |
| LZO	| Low–medium	| Very high	| Very high	| Low |

we can not find a single algorithm that can achieve best compression ratio and fastest compress / decompress speed at the same time, so there must be some trade offs.

Good compression ratio is useful when latency is not a priority, and IO or storage can be a problem.

fast compress speed are used when consuming big amount of data and mostly write intensive.

fast decompress speed are desired when latency matters on read intensive workload.

general guide lines when choose compression algorithms in Financial systems [A7]:

| Financial workload              | Algorithms to benchmark            | Main priority             |
| ------------------------------- | ---------------------------------- | ------------------------- |
| Exchange feed ingestion         | None / protocol-native compression | Minimum latency           |
| Internal market-data messaging  | LZ4, Snappy                        | Throughput                |
| Kafka market-data distribution  | LZ4, Zstd, Snappy                  | Bandwidth vs CPU          |
| Real-time order-book processing | LZ4, no compression                | Predictable latency       |
| Historical tick storage         | Zstd, LZ4HC                        | Storage efficiency        |
| Historical tick retrieval       | Zstd, LZ4                          | Decompression speed       |
| Backtesting datasets            | Zstd, LZ4                          | Read throughput           |
| Risk calculation data           | LZ4, Zstd                          | Memory and CPU            |
| Regulatory reporting            | Gzip, Zstd                         | Compatibility and storage |
| Web trading applications        | Brotli, Zstd, gzip                 | Network transfer          |
| Long-term archives              | Zstd, LZMA                         | Storage cost              |

##### 4.3.2 In practice

Real-world implementations demonstrate that compression strategies should be selected according to workload characteristics rather than compression ratio alone.

**1. kdb+: Tiered compression for financial data [13, 14]**

kdb+ uses different storage tiers to balance performance and cost:
- **Hot (RDB):** Recent data is kept in memory, prioritizing low latency and fast ingestion.
- **Warm (IDB):** Intraday data uses moderate compression to balance storage and query performance.
- **Cold (HDB):** Historical data can use more aggressive compression to reduce storage costs.

The KX case study using NYSE TAQ data illustrates how the optimal algorithm also depends on storage hardware and whether workloads are CPU- or I/O-bound.

**2. Uber: Benchmark serialization and compression together [8]**

Uber evaluated serialization formats and compression algorithms using production data. Its experience highlights the importance of benchmarking the complete pipeline, including serialization, compression, and decompression, rather than evaluating codecs in isolation.

**3. eBay: Reduce network I/O [3]**

eBay investigated compression for its shopping-cart service, comparing algorithms such as Snappy, LZ4, and Gzip. The results demonstrate the importance of balancing bandwidth savings, CPU overhead, and payload size.

**4. Databento: Zstd for historical market data [12]**

Databento uses Zstd for historical market-data distribution, benefiting from its balance of compression ratio and decompression speed. This illustrates why batch-oriented historical data can benefit from different strategies than latency-sensitive real-time feeds.

**Key takeaway:** Production systems often combine multiple algorithms. The right choice depends on data characteristics, access patterns, hardware, and the trade-offs between CPU, latency, throughput, and storage costs.

## 5. Implementation
### 5.1 Use cases

we have total around 30 modules, and we can consider divide them into 2 groups:

* latency sensitive

include RFQ related, and curves data etc

* storage sensitive

Mainly EOD grid jobs in the evening, we care not much about latency, but need process large amount of data and transfer to and from cloud, that make compression ratio with higher priority, but also need to keep in mind, we need to finish all these jobs within 30 minutes when doing recovery.

### 5.2 Infrastructure

our current Infrastructure include:

Kafka
RabbitMq
EMA
Redis
K8s
Cloud
Grid engines
Stream-based mircoservices

And our data tiers include:

* 1st tier, in memory cache of each module
* 2nd tier, Redis and clownfish
* 3rd tier, RocksDB
* 4th tier, CL, storages service

### 5.3 Current implementation

Our data pipelines and stores implemented as:

* Home made local cache (stores)

* RocksDB to save memory

* Clownfish and Redis as remote in memory cache

* CL + storages service for persistent data

* C++ + Solid + Orca

  In our case, we have model implemented with C++, Solid handle business data, include serialization / deserilization to and from json, and IT code for cache, service lifecycle, and integration.

* Encoding:

  Mostly our internal with Json encoding, some Protobuf, thrift, without column oriented encoding so far.

  Curve data with RWF + lz4/zlib.[28]
  > The LSEG Real-Time SDK (EMA/ETA) uses Refinitiv Wire Format (RWF)—a compact binary format—for message encoding, paired with LZ4 or ZLIB compression at the transport layer.

* Compression:

  gzip on some data from CL, and in Redis

### 5.4 proposed improvements

* Review requirements and implementation of impotant data and modules, find pain points
* Make sure data are in the right tier
* Consider column based storage and encoding if necessary
* Encoding + compression as stand alone module, change encoding and compression if necessary
* measure performance

### 5.5 General Guidelines

- **Start with bottlenecks:** Identify whether each module is CPU-, memory-, network-, or I/O-bound before selecting an algorithm.
- **Use workload-specific strategies:** Prioritize latency for real-time services and compression ratio for historical storage and batch processing [13, 14].
- **Benchmark the complete pipeline:** Include serialization, encoding, compression, and decompression using representative production data [8].
- **Measure system impact:** Track CPU, memory, throughput, latency, storage, and recovery time—not just compression ratio.
- **Keep it flexible:** Support multiple algorithms and gradual rollout, with compatibility and rollback mechanisms.
- **Optimize iteratively:** Validate improvements in production and revisit decisions as workloads evolve.

## 6. Experiment

As Uber, Ebay and Kx examples, test 3 metrics, and latency, storage of whole service.
Also measure influence on CPU and memory usage.

We are supposed to do the same measure latency, storage, and CPU, Memory usage on different servcies. Good examples are KX case study. [14]

## 7. Related Works and What's Next

Existing research and industry experiences provide useful guidance from different perspectives:

- **Compression algorithms:** Facebook introduced Zstd and explained its design trade-offs [2]. TigerData categorizes time-series compression techniques by data type [4], while Databento discusses Zstd selection for financial market data [12].
- **Encoding and storage:** ClickHouse demonstrates the benefits of combining type-aware encoding with general-purpose compression [9]. Research such as Gorilla [5], BtrBlocks [15], and DuckDB's lightweight compression [25] explores efficient encoding for time-series and analytical workloads.
- **Industry experience:** KX provides practical guidelines for tiered compression and detailed experiments on financial data [13, 14]. Uber and eBay offer useful serialization and compression benchmarks [3, 8], although their results are relatively old. Adevinta highlights compatibility and migration considerations [11].
- **Storage formats:** Research comparing Arrow, Parquet, and ORC provides insights into columnar storage trade-offs [23, 24].

**What's next:** Existing results provide useful starting points, but they cannot directly determine the best solution for our systems. We should benchmark candidate approaches using representative financial data and our actual infrastructure, measuring compression ratio, CPU, memory, throughput, and end-to-end latency.

## 8. Summary

Compression can reduce storage, memory usage, and network traffic, and improve performance when I/O is the bottleneck. However, CPU overhead and latency must also be considered.

There is no universally optimal algorithm. The best solution depends on data characteristics, access patterns, infrastructure, and workload priorities. Combining type-aware encoding with general-purpose compression can provide further benefits [8, 9].

For our systems, we should first identify bottlenecks, establish measurable baselines, and benchmark alternatives using representative financial data. Different modules and data tiers may require different strategies. Changes should be introduced incrementally and validated through production measurements.

## 9. References

1. [zstd on Wikipedia](https://en.wikipedia.org/wiki/Zstd)
2. [*Original post from FB: Smaller and faster data compression with Zstandard - 2016-08-31](https://engineering.fb.com/2016/08/31/core-infra/smaller-and-faster-data-compression-with-zstandard/)
3. [Ebay example - Jan 31, 2017](https://innovation.ebayinc.com/stories/how-ebays-shopping-cart-used-compression-techniques-to-solve-network-io-bottlenecks/)
4. [*TigerData (Timescale): Time-Series Compression Algorithms Explained](https://www.tigerdata.com/blog/time-series-compression-algorithms-explained)
5. [Gorilla: A Fast, Scalable, In-Memory Time Series Database (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)
6. [Cross-Domain Benchmarking of Lossless Compression for Floating-Point Data (VLDB 2024)](https://www.vldb.org/pvldb/vol17/p1418-tao.pdf)
7. [Mironsoft: Brotli vs. Zstandard (Zstd): A Practical Compression Comparison](https://www.mironsoft.de/en/blog/performance-brotli-vs-zstd-compression-compared)
8. [Uber Engineering: How Uber Evaluated JSON Encoding and Compression Algorithms - February 16, 2016](https://www.uber.com/nl/en/blog/trip-data-squeeze-json-encoding-compression/)
9. [*ClickHouse Engineering: Database compression: encodings, codecs and ratios - May 6, 2026](https://clickhouse.com/resources/engineering/database-compression)
10. [Integrating Compression and Execution in Column-Oriented Database Systems, SIGMOD 2006](http://www.cs.umd.edu/~abadi/papers/abadisigmod06.pdf)
11. [Medium (Rodrigo Molina): A Bumpy Ride Compressing JSON Data - May 12, 2025](https://medium.com/@molina.rodrigo/a-bumpy-ride-compressing-json-data-c25990117663)
12. [databento - Zstd vs. zlib: market data compression - November 07, 2023](https://databento.com/blog/zstd-vs-zlib)
13. [KX Systems: Mastering kdb+ compression: Insights from the financial industry - 2025-06-02](https://kx.com/blog/mastering-kdb-compression-insights-from-the-financial-industry/)
14. [KX FSI case study](https://code.kx.com/q/kb/compression/fsicasestudy/)
15. [Kuschewski et al., BtrBlocks: Efficient Columnar Compression for Data Lakes, SIGMOD 2023](https://www.cs.cit.tum.de/fileadmin/w00cfj/dis/papers/btrblocks.pdf)
16. [Apache ORC (Optimized Row Columnar)](https://orc.apache.org/)
17. [Apache Arrow](https://arrow.apache.org/)
18. [Apache Parquet](https://parquet.apache.org/)
19. [Pareto efficiency](https://en.wikipedia.org/wiki/Pareto_efficiency)
20. [NYSE TAQ data](https://ftp.nyse.com/Historical%20Data%20Samples/DAILY%20TAQ/)
21. [Silesia corpus](http://sun.aei.polsl.pl/~sdeor/index.php?page=silesia)
22. [google firefly](https://cloud.google.com/blog/products/networking/understanding-the-firefly-clock-synchronization-protocol)
23. [A Deep Dive into Common Open Formats for Analytical DBMSs](https://www.microsoft.com/en-us/research/wp-content/uploads/2024/02/p3044-liu.pdf#page=6)
24. [Data Formats in Analytical DBMSs: Performance Trade-offs and Future Direction](https://arxiv.org/pdf/2411.14331)
25. [Lightweight Compression in DuckDB](https://www.duckdb.org/2022/10/28/lightweight-compression)
26. [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841832)
27. ["Designing Data intensive applications"](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)
28. [Refinitiv Real-Time API](https://developers.lseg.com/content/dam/devportal/api-families/real-time/real-time-sdk-c/documentation/overview-and-concepts/api_concepts_guide.pdf)

### 8.1 Answers from AI

1. [Google gemini - comparing compression Algos on Json and Finance](https://share.google/aimode/MZEGaldP3Ss9rOTxW)
2. [from Google AI: some tech blogs and papers of compression algos](https://share.google/aimode/p0jeTIEOrN7812i7w)
3. [Google's answer - url not valid any more](https://share.google/aimode/RrYoWY7Uq597Skwqj)
4. [OpenAI explain compression on market data](https://chatgpt.com/s/t_6b0a991e6ab88191825dca9f97adfcf6)
5. [some tech blogs or papers regarding compression choice and evaluation , prefer related to finical industry](https://chatgpt.com/s/t_6b3270b0837c8191bfba67c2291e571d)
6. [frequently used compression algos and their use cases](https://chatgpt.com/s/t_6b33e620416081919a2de3f5b5a2145c)
7. [compression algos use cases in finance](https://chatgpt.com/s/t_6b33eb94557481919d4178a3b4ce797c)
