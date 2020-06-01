## Data Ingestion: ETL FileStream
1. Start by setting up EMR Cluster https://github.com/kfmendoza/dataproj-retail/wiki/AWS-Elastic-MapReduce-(EMR)-Cluster-Setup

1. Open https://github.com/kfmendoza/dataproj-retail/tree/master/stream-etl and generate the executable jar
  <br> __`mvn clean install`__

1. Copy the jar file from your /target folder to s3:
  <br> __`aws s3 cp stream-etl-0.0.1.jar s3://dataproj-executables/retail/stream-etl/`__

1. Invoke the streaming app in EMR
   <br> __`aws emr add-steps --cluster-id j-33SNN0ZD8QISS --steps Type=spark,Name=RetailStreamEtl,Args=[--deploy-mode,client,--master,yarn,--conf,spark.yarn.submit.waitAppCompletion=true,--num-executors,2,--executor-cores,3,--executor-memory,3g,--class,com.kbmendoza.dataproj.retail.streametl.StreamEtlApplication,s3://dataproj-executables/retail/stream-etl/stream-etl-0.0.1.jar],ActionOnFailure=CONTINUE`__

- _This is equivalent to running this in the cluster:_
<br>`spark-submit --deploy-mode client --master yarn --conf spark.yarn.submit.waitAppCompletion=true --num-executors 2 --executor-cores 3 --executor-memory 3g --class com.kbmendoza.dataproj.retail.streametl.StreamEtlApplication s3://dataproj-executables/retail/stream-etl/stream-etl-0.0.1.jar`
