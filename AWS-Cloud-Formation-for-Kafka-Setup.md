# Before you Begin
To implement the architecture, establish an AWS account, then download and configure the AWS CLI.

# Kafka setup using CloudFormation
An AWS CloudFormation template can be used to deploy an Apache Kafka cluster:
1. Download the CloudFormation template [here](insert github link)
1. In the CloudFormation console, choose Create Stack.
1. Choose Upload a template to Amazon S3 template URL.
1. Choose Next.
1. Name and enter the parameters.
1. Optionally, specify a tag for the instance. Choose Next.
1. Review choices, check the IAM acknowledgement, and then choose Create.
The stack takes several minutes to complete as it creates the EC2 instance and provisions Apache Kafka and its prerequisites.

Return to the CloudFormation console. When the CloudFormation stack status returns CREATE_COMPLETE, your EC2 instance is ready. On the Output tab, note the DNS names for Kafka ZooKeeper and broker.

## Create Kafka topics
Kafka maintains feeds of messages in topics. A topic is a category or feed name to which messages are published. To create a Kafka topic, use the following instructions.
1. Log in to the ZooKeeper EC2 instance
1. Execute the following command to create a Kafka topic called "weblogs" and "clickstream":
__`cd /app/kafka/kafka_2.12-0.10.2.0/bin/
./kafka-topics.sh --zookeeper <<zookeeperinstanceDNS>>:2181 --create --topic weblogs --partitions 2 --replication-factor 1`__
