## Files Stream (Invoice): 
- Download a sample of the the dataset [here](https://archive.ics.uci.edu/ml/machine-learning-databases/00352/). Information [here](https://archive.ics.uci.edu/ml/datasets/online+retail). For a sample of converted CSV version, see https://github.com/kfmendoza/dataproj-retail/blob/master/dataset/OnlineRetail.csv
- The new CSV files following the same format are expected to be dumped to s3 https://dataproj-data.s3.amazonaws.com/retail/input/invoice-dump/
- This will be processed by the FileStreamEtlService, see https://github.com/kfmendoza/dataproj-retail/wiki/Data-Ingestion-and-ETL---FileStream

## Kafka Stream (Clickstream and WebLogs)
- Data is simulated using a data generator see https://github.com/kfmendoza/dataproj-retail/tree/master/fake-data-generator 
- Setup Kafka stream by:
   1. Starting Kafka cloud formation https://github.com/kfmendoza/dataproj-retail/wiki/AWS-Cloud-Formation-for-Kafka-Setup
   2. Starting fake REST server https://github.com/kfmendoza/dataproj-retail/tree/master/fake-data-generator/fake-data-rest-server
   3. Starting Kafka Producer https://github.com/kfmendoza/dataproj-retail/tree/master/fake-data-generator/fake-data-producer

## RDBMS (CRM, etc):
- Customer table (We will just be extracting customer_id, birth_date, and gender)
- Countries with their ISO 2-letter code here https://github.com/kfmendoza/dataproj-retail/blob/master/dataset/country.csv
