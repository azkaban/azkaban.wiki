# Near-term

## Q2 2017

* Scale out web servers & scheduler (Removes SPOF from web servers, easier to scale)
* Executor Pools (Combine multiple Azkaban clusters into single Azkaban cluster)
* Provide alternative storage mechanisms such as NFS, HDFS for storing Project zip files in addition to database
* Make AJAX endpoints (i.e. for running and getting information on flows) RESTful

## Mid Term (End of 2017)

* Improve job type plugin interfaces
* Triggers - such as Data availability triggers
* Conditional branching
* Flow to Flow dependency
* Better tooling for testing and remote executions
* Scheduler improvements - Multi cron + End date for a schedule
* Resource Isolation

# Future ideas

* Hive Metastore browser
* Pluggable executors (e.g. launching YARN containers)
* Launching and monitoring long-living jobs (i.e. Samza, Storm, etc)
* Executor high-availability

# Backlog

* New visualizers (Hive, Tez)
* Introduce event driven executions
