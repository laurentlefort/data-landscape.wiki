### Cloud-based DBs 

An Ngoc Lam, Brian Elvesæter, Francisco Martin-Recuerda (2023) Evaluation of a Representative Selection of SPARQL Query Engines using Wikidata 
https://2023.eswc-conferences.org/wp-content/uploads/2023/05/paper_Lam_2023_Evaluation.pdf   SINTEF

GitHub: Analysis and supplementary information for the paper, including queries, execution logs, query results and scripts. https://github.com/SINTEF-9012/rdf-triplestore-benchmark

### Benchmarking / Comparison

MONDECA 
* 2021 G. Atemezing  Benchmarking AWS Neptune Over Real-World Datasets https://hal.archives-ouvertes.fr/hal-03132794/document
* Other benchmarking pubs on Ghislain's home page https://perso.linkedvocabs.org/#publications
* posb Bench (Publications Office Benchmark) https://github.com/gatemezing/posb
*  Dump of RDF dataset used by PO for a Graph Database benchmark, 2022 https://zenodo.org/record/7569905#.Y_RSfyZByUk 
* ESWC workshop paper: Benchmarking Commercial RDF Stores with Publications Office Dataset https://ceur-ws.org/Vol-2110/paper6.pdf  and https://www.slideshare.net/ghislainatemezing/benchmarking-commercial-rdf-stores-with-publications-office-dataset

### KGs for Hybrid approaches

CoDEX https://github.com/tsafavi/codex
* by Tara Safavi https://tsafavi.github.io/  
* co-author of Graph Summarization Methods and Applications: A Survey https://dl.acm.org/doi/pdf/10.1145/3186727

SEM@K: IS MY KNOWLEDGE GRAPH EMBEDDING MODEL SEMANTIC-AWARE?
https://arxiv.org/pdf/2301.05601.pdf  and https://github.com/pmonnin/YAGO4-LP

Workshop "Application of Reasoning on Complex and Evolving Data: Methods and Use-Cases" @ the Knowledge Graph Conference
* Pierre Monnin Discovering alignment relations with Graph Convolutional Networks: a biomedical case study  [Slides] https://www.irit.fr/ROCED/evenement/pres/pmonnin.pdf
* https://pmonnin.github.io/ https://github.com/pmonnin/kgpm

A design space for RDF data representations https://link.springer.com/article/10.1007/s00778-021-00725-x

Extraction of Validating Shapes from very large Knowledge Graphs https://www.vldb.org/pvldb/vol16/p1023-rabbani.pdf and https://relweb.cs.aau.dk/qse/
* https://github.com/dkw-aau/qse / 
* https://github.com/dkw-aau/qse/blob/main/VLDB_Reproducibility.md


Evaluating regular path queries under the all-shortest paths semantics https://arxiv.org/pdf/2204.11137.pdf
* MilleniumDb https://github.com/MillenniumDB/MillenniumDB

Lassila RDF-star use cases https://lists.w3.org/Archives/Public/public-rdf-star/2021Dec/att-0001/rdf-star-neptune-use-cases-20211202.pdf

### RDF Graph databases - Older but interesting use cases

Kämpgen, B., & Harth, A. (2013). No size fits all–running the star schema benchmark with SPARQL and RDF aggregate views  https://aifb.kit.edu/images/8/8e/Kaempgen_harth_ssb-benchmark_ESWC-2013_own_version.pdf

SSB-QB4OLAP A benchmark for QB4OLAP queries https://github.com/lorenae/ssb-qb4olap

### Linked Data Benchmark Council

LDBC FinBench https://github.com/ldbc/ldbc_finbench_docs

DLUBM LD-Fu Evaluation https://github.com/fekepp/dlubm-ldfu-eval and https://github.com/fekepp/dlubm

(2017) Graph Benchmark Suite for Databases and Pattern Matching Toolkits 
https://github.com/ssrangan/GraphBench 
* Graph Mining Using SPARQL https://github.com/ssrangan/gm-sparql

### Non RDF Graph databases

Ravat, F., Song, J., Teste, O., & Trojahn, C. (2020). Efficient querying of multidimensional RDF data with aggregates: Comparing NoSQL, RDF and relational data stores. International Journal of Information Management, 54, 102089.
https://hal.science/hal-03079830v1/preview/JOURNAL_ijim_iblid.pdf

2023 High-Performance Graph Databases That Are Portable, Programmable, and Scale to Hundreds of Thousands of Cores  https://arxiv.org/pdf/2305.11162.pdf

2022 MOHAMED RAGAB Bench-Ranking: A Prescriptive Analysis Approach for Large Knowledge Graphs Query Workloads
https://dspace.ut.ee/bitstream/handle/10062/88356/ragab_mohamed.pdf?sequence=1&isAllowed=y  https://github.com/DataSystemsGroupUT/SPARKSQLRDFBenchmarking  

2021 1st workshop on Squaring the circle on graphs https://mosaicrown.github.io/scg2021/

TigerGraph on Neptune https://www.tigergraph.com/blog/amazon-neptune/
* https://cdn2.hubspot.net/hubfs/4114546/Collateral/TigerGraph_Benchmark_Report.pdf
* https://github.com/gaolk/graph-database-benchmark

(2019) In-Depth Benchmarking of Graph Database Systems with the Linked Data Benchmark Council (LDBC) Social Network Benchmark (SNB)
https://arxiv.org/pdf/1907.07405.pdf Neo4J vs. TigerGraph

Gábor Szárnyas openCypher Meetup @ NYC Academic research on graph processing: connecting recent findings to industrial technologies
* https://s3.amazonaws.com/artifacts.opencypher.org/website/ocmeetup/academic-research-on-graph-processing.pdf
* https://github.com/szarnyasg/relational-graph-processing
* https://github.com/szarnyasg/awesome-cypher  
* --> https://github.com/jbmusso/awesome-graph

Matteo Lissandrini, Martin Brugnara et al https://github.com/szarnyasg/graph-databases-testsuite

Y. Tian.  The World of Graph Databases from An Industry Perspective  https://humming80.github.io/papers/graphSurvey.pdf SIGMOD Record (to appear), 2022. via https://humming80.github.io/publication.html

Measure Azure Cosmos DB for NoSQL performance with a benchmarking framework
https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/benchmarking-framework?tabs=azure-portal

### Big Data benchmarks (all kinds)

2020 Deliverable D1.2 DataBench Framework – with Vertical Big Data Type benchmarks 
https://www.databench.eu/wp-content/uploads/2020/07/databench-d1.2-databench-framework-with-vertical-big-data-type-ver.2.1-public.pdf

### Read / Write benchmarks

Püroja, D., Waudby, J., Boncz, P., & Szárnyas, G. (2023). The LDBC Social Network Benchmark Interactive workload v2: A transactional graph query benchmark with deep delete operations.
* https://arxiv.org/pdf/2307.04820
* https://github.com/ldbc/ldbc_snb_datagen_spark

LDBC Social Network Benchmark Interactive v2.0
https://homepages.cwi.nl/~boncz/msc/2023-DavidPuroja.pdf

2023 The LDBC Financial Benchmark (version 0.1.0) https://arxiv.org/pdf/2306.15975.pdf
* https://ldbcouncil.org/benchmarks/finbench/finbench-talk-16th-tuc.pdf

Agnos.ai https://benchmark.agnos.ai/

### Misc.

A design space for RDF data representations https://link.springer.com/article/10.1007/s00778-021-00725-x

Extraction of Validating Shapes from very large Knowledge Graphs https://www.vldb.org/pvldb/vol16/p1023-rabbani.pdf 
* https://relweb.cs.aau.dk/qse/
* https://github.com/dkw-aau/qse
* https://github.com/dkw-aau/qse/blob/main/VLDB_Reproducibility.md

2021 1st workshop on Squaring the circle on graphs https://mosaicrown.github.io/scg2021/

(2019) In-Depth Benchmarking of Graph Database Systems with the Linked Data Benchmark Council (LDBC) Social Network Benchmark (SNB)
https://arxiv.org/pdf/1907.07405.pdf Neo4J vs. TigerGraph

Matteo Lissandrini, Martin Brugnara et al https://github.com/szarnyasg/graph-databases-testsuite
