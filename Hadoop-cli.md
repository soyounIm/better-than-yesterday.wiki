## hdfs dfsadmin -report 
## hdfs haadmin -getServiceState nn1
## hdfs-site.xml = dfs.hosts.exclude,include
## hdfs dfsadmin -refreshNodes

yarn-site.xml
yarn.scheduler.maximum-allocation-mb 36 GB
yarn.scheduler.minimum-allocation-mb 1024 MB
yarn.nodemanager.resource.memory-mb 36864 mb
yarn.nodemanager.resource.cpy-vcores 12

spark.executor.memory 4g
