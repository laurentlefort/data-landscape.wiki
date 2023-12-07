### Big Graphs

2023 The Quest for Schemas in Graph Databases https://amw2023.org/talks/kn/AngelaBonifati-AMW-Keynote-2023.pdf

2020 The Future is Big Graphs! A Community View on Graph Processing Systems https://arxiv.org/pdf/2012.06171.pdf

2022 Big Graph Processing https://cs.ulb.ac.be/conferences/ebiss2022/slides/bonifati_zhang_1.pdf

### Family 1: SPARQL and OWL reasoning

Location-Index / Digital Atlas (GA/Surround Australia)
* https://github.com/GeoscienceAustralia/ga-daa-training
* https://www.mail-archive.com/users@jena.apache.org/msg19887.html

Address register (LINDAS / Zazuko)
* https://lindas.admin.ch/graph-explorer/ (Ontodia deployed live)
* https://github.com/zazuko/fuseki-geosparql

Linked Data at the Swiss Federal Archives Status Report
* https://ceur-ws.org/Vol-3019/LinkedArchives_2021_paper_21.pdf
* https://blog.archiveshub.jisc.ac.uk/2018/05/09/is-linked-data-an-appropriate-technology-for-implementing-an-archives-catalogue/
* https://github.com/SwissFederalArchives/LD-Tutorials

EU Publication Office: statistical  classifications
* Eurostat Vocabulary Publishing Pipelines 

Linked Open Statistical Data Hub 

Coypu project: Fuseki, Skynet (SANSA) 
Cognitive Economy Intelligence Plattform für die Resilienz wirtschaftlicher Ökosysteme (CoyPu)
* https://coypu.org/ 
* https://gitlab.com/coypu-project?sort=latest_activity_desc
* https://gitlab.com/coypu-project/tools/ontodia-graph-explorer
* Base Platform for Knowledge Graphs with Free Software paper
* Scaling RML and SPARQL-based Knowledge Graph Construction with Apache Spark https://openreview.net/pdf?id=_M2vZT_dra

ISTAT Statistical Register Integration using Virtual Graph (ODBM/Monolith) 
* 2023 A Knowledge Representation Approach for Modeling Aggregates: A case study at ISTAT https://www.ital-ia2023.it/submission/61/paper
* Monolith http://www.monolith.obdasystems.com/monolith-user-manual/
via Convegno Nazionale CINI sull'Intelligenza Artificiale https://www.ital-ia2023.it/

* Cinzia Daraio, Simone Di Leo & Monica Scannapieco  (2022) Accounting for quality in data integration systems: a completeness-aware integration approach https://link.springer.com/article/10.1007/s11192-022-04266-0 RISIS example
* Marco Angelini, Cinzia Daraio, Maurizio Lenzerini, Francesco Leotta & Giuseppe Santucci  (2020) Performance model’s development: a novel approach encompassing ontology-based data access and visual analytics https://link.springer.com/article/10.1007/s11192-020-03689-x
* Roberta Radini, Monica Scannapieco, Laura Tosco (2018) The Italian Integrated System of Statistical Registers: Design and Implementation of an Ontology-based Data Integration Architecture https://www.istat.it/it/files/2018/11/Scannapieco_original-paper.pdf Family example
* On the Experimental Usage of Ontology-based Data Management for the Italian Integrated System of Statistical Registers: Quality Issues https://cs.unibg.it/savo/papers/q2018.pdf
* (2016) The advantages of an Ontology-Based Data Management approach: openness, interoperability and data quality https://iris.uniroma1.it/retrieve/handle/11573/872809/1803249/Daraio_preprint_The-advantages_2016.pdf
* Lorenzo Lepore, Giacomo Ronconi, Marco Ruzzi, Valerio Santarelli (2021) Monolith 2.0: the Semantic OBDM Knowledge Graph Platform https://ceur-ws.org/Vol-2980/paper353.pdf
* Babalou, S. (2022). What is needed in a Knowledge Graph Management Platform? A survey and a proposal. https://openreview.net/pdf?id=SFIx1eHodWc

2023 When I use a (complex) SPARQL query to infer something is it reasoning Stardog vs GraphDb https://stackoverflow.com/questions/75514729/when-i-use-a-complex-sparql-query-to-infer-something-e-g-that-a-is-in-some-r

Stardog vs. GraphDb (in French)
* ARCHITECTURE Open Emploi Framework open-source pour la création de chaînes de traitement sémantique pour les données de l’entreprise - Big Linked Data https://www.dataregionsud.fr/wp-content/uploads/2021/08/Open-Emploi_Benchmark-des-differents-triple-stores-V2_CCBYSA.pdf
* ANALYSE DES DIFFÉRENTS TRIPLE STORES Etat de l’art au 30 août 2018, revu en avril 2020 https://www.dataregionsud.fr/wp-content/uploads/2021/12/Open-Emploi_Architecture_Infrastructure_CCBYSA.pdf Slide 9 with 2018 or 2020 license cost comparison

Matthew Kujawinski, Christophe Guéret, Chandan Kumar, Brennan Woods, Pavel Klinov, Evren Sirin (2021) On Constructing Enterprise Knowledge Graphs Under Quality and Availability Constraints https://link.springer.com/chapter/10.1007/978-3-030-88361-4_41

RDFox https://www.oxfordsemantic.tech/rdfox

### Family 2: Graph Databases claiming to be better than triple stores in specific areas

#### Longitudinal Knowledge Graph

Graph Feature Engineering for Longitudinal Data (aka Time Series) https://annals-csis.org/Volume_30/drp/pdf/45.pdf

Analyzing longitudinal Data in Knowledge Graphs utilizing shrinking pseudo-triangles https://annals-csis.org/Volume_30/drp/pdf/45.pdf

2023 Graph Feature Engineering for Longitudinal Data (aka Time Series) https://www.linkedin.com/pulse/graph-feature-engineering-longitudinal-data-aka-time-series-tallman

Giabelli, A., Malandri, L., Mercorio, F., & Mezzanzanica, M. (2022). GraphLMI: A data driven system for exploring labor market information through graph databases. Multimedia Tools and Applications, 81(3), 3061-3090.
https://dl.acm.org/doi/abs/10.1007/s11042-020-09115-x Paywalled, uses Cypher

#### Property Graph DBs

2023 DuckPGQ: Efficient Property Graph Queries in an analytical RDBMS https://www.cidrdb.org/cidr2023/papers/p66-wolde.pdf
* DuckDb https://duckdb.org/ Extensive SQL support; Direct Parquet & CSV querying

2023 The Quest for Schemas in Graph Databases https://amw2023.org/talks/kn/AngelaBonifati-AMW-Keynote-2023.pdf

PG-Schema: Schemas for Property Graphs https://arxiv.org/pdf/2211.10962.pdf

Property Graph Schema Working Group (PGSWG) https://ldbcouncil.org/gql-community/pgswg/ 

2022 The World of Graph Databases from An Industry Perspective https://arxiv.org/pdf/2211.13170.pdf

2023 Maciej Besta et al  Demystifying Graph Databases: Analysis and Taxonomy of Data Organization, System Designs, and Graph Queries
https://dl.acm.org/doi/pdf/10.1145/3604932  ACM Computing Surveys, June 2023 or https://arxiv.org/pdf/1910.09017.pdf

Maciej Besta et al 2023 High-Performance Graph Databases That Are Portable, Programmable, and Scale to Hundreds of Thousands of Cores  https://arxiv.org/pdf/2305.11162.pdf 

2023 Construction of Knowledge Graphs State and Challenges https://www.researchgate.net/publication/368716633_Construction_of_Knowledge_Graphs_State_and_Challenges/

2022 MOHAMED RAGAB Bench-Ranking: A Prescriptive Analysis Approach for Large Knowledge Graphs Query Workloads
https://dspace.ut.ee/bitstream/handle/10062/88356/ragab_mohamed.pdf?sequence=1&isAllowed=y  https://github.com/DataSystemsGroupUT/SPARKSQLRDFBenchmarking

2023 Chrontext: Portable SPARQL queries over contextualised time series data in industrial settings 
* https://www.sciencedirect.com/science/article/pii/S0957417423006516
* https://github.com/magbak/chrontext & https://github.com/magbak/chrontext_benchmarks

2021 RDF DATA AND COLUMNAR FORMATS Evaluation on the efficiency of columnar storage for the RDF data model
https://dariocurr.github.io/assets/doc/master_thesis.pdf

Guo, Q., Zhang, C., Zhang, S., & Lu, J. (2023). Multi-model query languages: taming the variety of big data. Distributed and Parallel Databases, 1-41. https://link.springer.com/article/10.1007/s10619-023-07433-1

### Family 3: Graph DB well coupled with Deep learning / Embeddings libraries

Tommaso Soru https://github.com/mommi84?tab=repositories 

2023 Arijit Khan Knowledge Graphs Querying https://homes.cs.aau.dk/~Arijit/Papers/KG_Query_Survey_SIGMOD_Record23.pdf

Deep Graph Library  https://www.dgl.ai/  (supported by AWS) and https://github.com/awslabs/dgl-ke

2020 SNOMED-CT Knowledge Graph Embeddings https://github.com/dchang56/snomed_kge
* Benchmark and Best Practices for Biomedical Knowledge Graph Embeddings: https://www.aclweb.org/anthology/2020.bionlp-1.18.pdf

2022 The DLCC Node Classification Benchmark for Analyzing Knowledge Graph Embeddings https://arxiv.org/pdf/2207.06014.pdf

2023 Building Bridges: Knowledge Graph Embeddings Respecting Logical Rules Embeddings Respecting Logical Rules
https://amw2023.org/talks/session3/AMW_Presentation-Aleksandar_Pavlovic.pdf

Job Posting-Enriched Knowledge Graph for Skills-based Matching https://arxiv.org/pdf/2109.02554.pdf NodeVec

An Open and Data-driven Taxonomy of  Skills Extracted from Online Job Adverts http://escoe-website.s3.amazonaws.com/wp-content/uploads/2018/08/29113127/ESCoE-DP-2018-13.pdf

2022 APEX: ZERO-SHOT CROSS-KNOWLEDGE GRAPH NAMED ENTITY EXTRACTION LEVERAGING WIKIFICATION http://essay.utwente.nl/90680/1/Wiefferink_MA_EEMCS.pdf

Knowledge Espresso  Dan McCreary on Graph Embeddings https://watch.knowledgegraph.tech/videos/knowledgeespresso-danmccreary

2020 Cloud Databases - A Survey https://courses.cs.washington.edu/courses/csed516/20au/lectures/2020-Cloud-DB-Survey-UW.pdf via via https://courses.cs.washington.edu/courses/csed516/20au/calendar/calendar.html

Heiko Paulheim (2023) Knowledge Graph Embeddings meet Symbolic Schemas or: what do they Actually Learn? https://www.uni-mannheim.de/media/Einrichtungen/dws/Files_People/Profs/heiko/talks/RuleMLRR_2023.pdf

### Family 4: Graph DB well coupled with NLP - Large Language Models tools

2022 APEX: ZERO-SHOT CROSS-KNOWLEDGE GRAPH NAMED ENTITY EXTRACTION LEVERAGING WIKIFICATION http://essay.utwente.nl/90680/1/Wiefferink_MA_EEMCS.pdf

OntoGPT is a Python package for the generation of Ontologies and Knowledge Bases using GPT. It is a knowledge extraction tool that uses a Large Language Models (LLMs) to extract semantic information from text.
https://github.com/monarch-initiative/ontogpt

2023 Structured prompt interrogation and recursive extraction of semantics (SPIRES): A method for populating knowledge bases using zero-shot learning https://arxiv.org/pdf/2304.02711

Epimorphics Writing ontologies with ChatGPT https://www.epimorphics.com/writing-ontologies-with-chatgpt/

Kurt Cagle Report (circa June 2023) https://thecaglereport.com/

Defeasible Reasoning with Large Language Models – Initial Experiments and Future Directions https://ceur-ws.org/Vol-3485/paper7687.pdf

### Family 5: Existential reasoning scenarios - compliance checking - hybrid solutions (including probabilistic reasoning)

Banca d'Italia ART 
* 2023 Reasoning over Financial Scenarios with the Vadalog System https://openproceedings.org/2023/conf/edbt/3-paper-154.pdf 
* 2022 Comparing Reasoning Systems https://www.bankit.art/projects/comparing-reasoning-systems 
* 2023 Model-Independent Design of Knowledge Graphs https://amw2023.org/talks/session3/Model-independent_design_of_KGs.pdf

Livio Robaldo, Francesco Pacenza, Jessica Zangari, Roberta Calegari, Francesco Calimeri, Giovanni Siragusa (2023) Efficient compliance checking of RDF data
* https://academic.oup.com/logcom/advance-article/doi/10.1093/logcom/exad034/7190757 SHACL rules, LegalTech, DLV2 reasoner
* https://github.com/liviorobaldo/compliancecheckingOnRDF

L. Robaldo, S. Batsakis, R. Calegari, F. Calimeri, M. Fujita, G. Governatori, M. Morelli, F. Pacenza, G. Pisano, K. Satoh, I. Tachmazidis, and J. Zangari Compliance checking on first-order knowledge with conflicting and compensatory norms—a comparison among currently available technologies. Artificial Intelligence and Law, in press, 2023. 
* https://link.springer.com/article/10.1007/s10506-023-09360-z
* Examples: https://github.com/liviorobaldo/compliancecheckers/blob/main/SHACL/licenceusecaseTBox.owl

Casanovas, Pompeu, Hashmi, Mustafa, Barnes, Jeffrey, de Koker, Louis, Ho-Pun Lam, Governatori, Guido, & Zeleznikow, John. (2020). Comments on Cracking The Code: Rulemaking For Humans And Machines (August 2020 draft) Comments on the draft OECD White Paper on Rules as Code, submitted on 27 August 2020 to the authors. Zenodo. https://doi.org/10.5281/zenodo.4166115 

Reasoning over Health Records with Vadalog a Rule-based Approach to Patient Pathways https://ceur-ws.org/Vol-3485/paper9111.pdf

### Misc. 

FROCKG - Fact Checking for Large Enterprise Knowledge Graphs https://frockg.eu/deliverables

Raphaël Conde Salazar, Clément Jonquet, Danai Symeonidou (2023) Classification of Linking Problem Types for Linking Semantic Data https://ebooks.iospress.nl/volumearticle/64021

### Reasoning in KGs 

Rebecca Jahn (2021) Reasoning in Knowledge Graphs Methods and Techniques https://repositum.tuwien.at/bitstream/20.500.12708/17187/1/Jahn%20Rebecca%20-%202021%20-%20Reasoning%20in%20Knowledge%20Graphs%20Methods%20and%20Techniques.pdf 

Liang, K., Meng, L., Liu, M., Liu, Y., Tu, W., Wang, S., ... & Sun, F. (2022). Reasoning over Different Types of Knowledge Graphs: Static, Temporal and Multi-Modal. https://arxiv.org/pdf/2212.05767.pdf  

Chen, Y., Li, H., Li, H., Liu, W., Wu, Y., Huang, Q., & Wan, S. (2022). An overview of knowledge graph reasoning: key technologies and applications. Journal of Sensor and Actuator Networks, 11(4), 78. https://www.mdpi.com/1961864 

And related resources:
* Awesome Knowledge Graph Reasoning https://github.com/LIANGKE23/Awesome-Knowledge-Graph-Reasoning 
* Awesome Deep Graph Reasoning https://github.com/yueliu1999/Awesome-Deep-Graph-Clustering
*  Awesome-LLM-KG https://github.com/RManLuo/Awesome-LLM-KG  + roadmap paper: Unifying Large Language Models and Knowledge Graphs: A Roadmap https://arxiv.org/abs/2306.08302 .
 
#### KG Construction 

Hofer, M., Obraczka, D., Saeedi, A., Köpcke, H., & Rahm, E. Construction of Knowledge Graphs: Current State and Challenges https://www.semantic-web-journal.net/system/files/swj3498.pdf

Hartmann, P. Enhancing user-controlled contexts: An innovative approach for handling complex scientific data.
https://project-archive.inf.ed.ac.uk/msc/20214776/msc_proj.pdf Master of Sc. Owl2Ready

Iglesias, E., Jozashoori, S., & Vidal, M. E. (2023). Scaling up knowledge graph creation to large and heterogeneous data sources. Journal of Web Semantics, 75, 100755.
https://arxiv.org/pdf/2201.09694.pdf

Torabinejad, M. (2020). Normalization Techniques For Improving The Performance Of Knowledge Graph Creation Pipelines (Master's thesis, Hannover: Gottfried Wilhelm Leibniz Universität Hannover).  https://www.repo.uni-hannover.de/bitstream/handle/123456789/10143/Normalization_techniques_for_Improving_the_performance_of_knowledge_graph_creation_pipelines.pdf?sequence=1&isAllowed=y

Galkin, M., Auer, S., Kim, H., & Scerri, S. (2016, February). Integration strategies for enterprise knowledge graphs. In 2016 ieee tenth international conference on semantic computing (icsc) (pp. 242-245). IEEE.  https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=2c73410b273a29e708820937821aa955fd74272b

Babalou, S. et al (2022) What is needed in a Knowledge Graph Management Platform? A survey and a proposal.
https://openreview.net/pdf?id=SFIx1eHodWc

 

 

 