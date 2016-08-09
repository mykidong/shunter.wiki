# Shunter

Shunter is a data delivery platform which supports data flow and simple streaming process.

## Conceptual Architecture

![shunter architecture](https://drive.google.com/open?id=0B8Rm0CfU_FDMRV9yd21PYWlZams)


## Required Features
* SourceSink: Sources/Sinks should support data stores like DB, File, Elasticsearch, HDFS(Avro, Parquet, JSON, CSV, etc). In particular, most SourceSink should support exactly once semantics.

* Spiegel(Mirror in German): Spiegel should move data from a data bus to another data bus without data lost.

* Flow Control: With drag and drop, data flow should be constructed with ease.

* Metrics Collector: For data process components monitoring, the metrics from the components should be collected in the standard way.

* Docker Control: All the data process components should be run in docker container, where docker containers should be automatically scaled out using tools like ansible, mesos, marathon, swarm, etc.




