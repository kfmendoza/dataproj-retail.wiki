# Before You Begin
1. __Sign Up for AWS__ : If you do not have an AWS account, complete the following steps to create one. To sign up for an AWS account, open [Signup](https://portal.aws.amazon.com/billing/signup). Follow the online instructions.

1. __Create AWS Access Keys__: go here [Security Credentials](https://console.aws.amazon.com/iam/home#security_credential) to create  a pair of "Access Key ID" and "Secret Access Key" strings. Download a text file containing such string pairs for safekeeping.

1. __Configure your AWS command-line access with your access keys__: after you have installed the AWS Command-Line Interface mentioned above, open a new command-line terminal and run command __`aws configure`__. Enter the following:
    - __Access Key ID__: use the relevant field from the Access Key you've set up
    - __Secret Access Key__: use the relevant field from the Access Key you've set up
    - __Region__: enter __us-east-1__

1. __Set up an `S3` storage bucket__: go to the [__AWS Simple Storage Service (AWS S3)__](https://console.aws.amazon.com/s3) console and __create a bucket in us-east-1__

1. __Set up an `EC2` key pair named "keypair"__: go to the [Northern California region for the Elastic Compute Cloud (EC2) service](https://us-east-1.console.aws.amazon.com/ec2/v2/#KeyPairs) and create a new security key pair named __"keypair"__. After the key pair is created, you'll be asked by AWS to download a file __`keypair.pem`__. Download it and keep it in a safe folder of your choice. 

1. __Create "Default Access Roles" for AWS EMR__:
    - Open a shell-script command-line terminal
        - ___Windows___: please use the __`Git Bash`__ terminal that ships with `Git` Bash. Don't use the Windows terminal.
    - Run command: __`aws emr create-default-roles`__

1. __Create an Inbound Rule to allow accessing the AWS EMR master server through the command-line__:
    - Visit the [__Northern California region for the Elastic Compute Cloud (EC2) service__ > __Security Groups__](https://us-east-1.console.aws.amazon.com/ec2/v2/home?region=us-east-1#SecurityGroups)
    - Find and click on the security group __`ElasticMapReduce-master`__
    - In the __Inbound__ tab underneath, click on __Edit__
    - Add the following inbound security rule, or make sure one such already exists:
        - Type: __SSH__
        - Protocol: __TCP__
        - Port Range: __22__
        - Source: __Anywhere__ (__0.0.0.0/0__)

# Launch Cluster
1. Open a shell-script command-line terminal
    - ___Windows___: please use the __`Git Bash`__ terminal that ships with `Git` Bash. Don't use the Windows terminal.

1. We will be using EC2 spot instances. Feel free to edit the instance types and the bid price.
    - Run command: __`aws emr create-cluster --name DataProject --release-label emr-5.30.0 --service-role EMR_DefaultRole --ec2-attributes InstanceProfile=EMR_EC2_DefaultRole,KeyName=dataproject-key --instance-fleets InstanceFleetType=MASTER,TargetSpotCapacity=1,InstanceTypeConfigs=['{InstanceType=m4.large,BidPrice=0.06}'] InstanceFleetType=CORE,TargetSpotCapacity=1,InstanceTypeConfigs=['{InstanceType=m4.large,BidPrice=0.06}'] --log-uri s3://dataproj-emr-logs --enable-debugging --no-auto-terminate --visible-to-all-users --applications Name=Hadoop Name=Hive Name=Spark Name=Tez --region us-east-1`__
    - __Note that you have to bid sufficiently high prices to get AWS to rent you the servers. If the management console shows your cluster status being "Provisioning" for more than 12 minutes, it is likely that your bid prices are too low. Terminate that cluster request and use the command-line to request for a new cluster at higher prices

1. Go to the [Management console](us-east-1.console.aws.amazon.com/elasticmapreduce) to check the status of your cluster

# Connect to, and use, the AWS EMR cluster

1. When the AWS EMR cluster has passed the _"Provisioning"_ and _"Bootstrapping"_ states and entered the ___"Running"___ or the subsequent ___"Waiting"___ state. It usually takes at least __30 minutes__ to enter either of these 2 states 

1. In the AWS EMR console, copy the "__Master public DNS__" (_e.g._, "ec2-54-183-23-201.us-west-1.compute.amazonaws.com"), and:
    - run the following command in the same `Git Bash` command-line terminal on Windows: __`sh connect -d <Master-Public-DNS>`__
    - when asked _"Are you sure you want to continue connecting (yes/no)?"_, accept by entering _"yes"_

1. Don't forget to terminate the cluster once done.

