# AWS Account and IAM Role

[[01 - AWS Acccount and IAM Role]]

# AWS Account and AWS Educate

If you do not have an AWS account yet, you need to register an AWS account first.

* [Register AWS Account](https://aws.amazon.com)

If you are a university educator or student, you can link your AWS account to the AWS Educate program. For educators, the AWS Educate program gives you $200 in AWS credits per educator (at member institutions) or $75 in AWS credits per educator (at non-member institutions). For students, teh AWS Educate program gives you $100 in credits at member institutions or $40 in credits at non-member institutions.

* [Join AWS Educate](https://aws.amazon.com/education/awseducate/)

# Create an IAM Role

STEP 1 - Go to the IAM Console by typing "IAM" in the AWS Console and select "IAM" from the drop down list.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-01.png)

STEP 2 - Click on "Roles" from the left hand side menu and then the "Create role" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-02.png)

STEP 3 - Select "AWS service" -> "EC2" -> "EC2 - Allows EC2 instances to call AWS services on your behalf", then click on the "Next: Permissions" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-03.png)

STEP 4 - Select "AdministratorAccess" from the list of policy names, then click on the "Next: Review" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-04.png)

STEP 5 - Enter "dewev3" for as the role name and "IAM Role for DEWE.v3 Demo" ad the role description, then click on the "Create role" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-05.png)

STEP 6- In the IAM role list, click on "dewev3", the IAM role we just created.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-06.png)

STEP 7 - Click on the "Trusted relationships" tab, click on the "Edit trusted relationship" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-07.png)

STEP 8 - In the text editor, enter the following policy and click on the "Update Trust Policy" blue button.

![IAM Role](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-08.png)

~~~~
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com",
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
~~~~

# Installation and Configuration

Launch an EC2 instance with an Ubuntu 16.04 AMI. The EC2 instance needs to have an IAM Role associate with it, allowing full access to Kinesis, S3 and SQS. SSH into the EC2 instance to install JDK, git, Maven, and the AWS CLI. Create an S3 bucket to store the package needed for your Lambda function.

~~~~
sudo apt-get update
sudo apt-get install git openjdk-8-jdk maven awscli
aws s3 mb s3://<your-bucket-name> --region us-east-1
~~~~

Then clone the source code from github. When you build the source code, we automatically upload the final package needed for your Lambda function to your S3 bucket. This action is defined in DEWE.v3/bin/upload.sh. As such, you need to edit this bash script to replace the name of the S3 bucket before building the source code. 

~~~~
cd ~
git clone https://github.com/qyjohn/Montage
git clone https://github.com/qyjohn/DEWE.v3/
cd DEWE.v3
pico bin/upload.sh
mvn package
~~~~

(1) In the Kinesis console, create a Kinesis Data Stream "dewev3" with 2 shards. 

![Kinesis](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-kinesis.png)

(2) In the SQS console, create two SQS Standard Queues "dewev3-job" and "dewev3-ack" and take note of both URL's.

![SQS](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-sqs.png)

(3) In the Lambda console, create a Lambda function with Java 8 runtime with "Author from Scratch". 

![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-function.png)

Function Code: "Upload a file from S3"
Runtime: Java 8
Handler: net.qyjohn.dewev3.worker.LambdaHandlerBase::deweHandler

You need to configure the Kinesis stream as the trigger for the Lambda function:

![Trigger](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-trigger0.png)
![Trigger](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-trigger1.png)


# Generating Montage Workflow Data

Run the following commands to generate a 0.10-degree Montage workflow for testing. This will create a folder Montage_0.10 with the required DAG (dag.xml) binaries (bin folder)and input data (workdir folder). If you want to generate bigger workflows, change the "0.10" in the command to a bigger number. For example, using "2.00" will generate a 2.00-degree Montage workflow.

~~~~
export PATH=$PATH:~/Montage/bin:~/DEWE.v3/bin:.
generate_montage_input 0.10
~~~~

Upload the test workflow to your S3 bucket:

~~~~
aws s3 cp --recursive Montage_0.10 s3://<your-bucket-name>/Montage_0.10/ --region us-east-1
~~~~

# Local Execution

To execute the workflow in local mode, set localExec=true in config.properties.

~~~~
jobStream=dewev3
jobTopic=dewev3_jobs
longQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-job
ackQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-ack
localExec=true
localPerc=15
cleanUp=true
~~~~

Run the workflow scheduler with the following command:

~~~~
cd DEWE.v3
java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler <your_bucket_name> Montage_0.10
~~~~

The following output indicated that the jobs are being executed locally by net.qyjohn.dewev3.worker.LambdaLocalExecutorV2.

~~~~
ubuntu@ip-10-0-0-76:~/DEWE.v3$ java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler usyd.qyjohn.net Montage_0.10
2018-02-14 00:44:38,040 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Parsing workflow definitions...
2018-02-14 00:44:38,328 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflow -  The workflow does not long-running job definition long.xml.
2018-02-14 00:44:38,328 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflow -  Workflow scheduler enforces local execution. All jobs are treated as long-running jobs.
2018-02-14 00:44:38,733 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Begin workflow execution.
2018-02-14 00:44:38,733 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000002:	mProjectPP
2018-02-14 00:44:38,777 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000001:	mProjectPP
2018-02-14 00:44:38,807 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000004:	mProjectPP
2018-02-14 00:44:38,829 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000003:	mProjectPP
2018-02-14 00:44:38,838 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000006:	mProjectPP
2018-02-14 00:44:38,851 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000005:	mProjectPP
2018-02-14 00:44:38,859 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000008:	mProjectPP
2018-02-14 00:44:38,867 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000007:	mProjectPP
2018-02-14 00:44:39,103 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000002	mProjectPP
2018-02-14 00:44:39,115 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000006	mProjectPP
2018-02-14 00:44:39,616 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000008	mProjectPP
2018-02-14 00:44:43,585 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000001	mProjectPP
2018-02-14 00:44:43,734 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000005	mProjectPP
2018-02-14 00:44:43,990 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000002 is now completed.
2018-02-14 00:44:44,003 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000006 is now completed.
2018-02-14 00:44:44,025 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000008 is now completed.
2018-02-14 00:44:44,027 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000021:	mDiffFit
2018-02-14 00:44:44,265 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000004	mProjectPP
2018-02-14 00:44:46,325 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000003	mProjectPP
2018-02-14 00:44:46,402 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000001 is now completed.
2018-02-14 00:44:46,403 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000009:	mDiffFit
2018-02-14 00:44:46,746 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000007	mProjectPP
2018-02-14 00:44:47,696 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000021	mDiffFit
2018-02-14 00:44:48,799 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000005 is now completed.
2018-02-14 00:44:48,803 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000018:	mDiffFit
2018-02-14 00:44:48,810 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000020:	mDiffFit
2018-02-14 00:44:48,920 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000009	mDiffFit
2018-02-14 00:44:49,004 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000004 is now completed.
2018-02-14 00:44:49,004 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000017:	mDiffFit
2018-02-14 00:44:49,013 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000015:	mDiffFit
2018-02-14 00:44:49,042 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000021 is now completed.
2018-02-14 00:44:49,794 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000018	mDiffFit
2018-02-14 00:44:49,826 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000015	mDiffFit
2018-02-14 00:44:49,927 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000017	mDiffFit
2018-02-14 00:44:49,983 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000007 is now completed.
2018-02-14 00:44:49,984 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000016:	mDiffFit
2018-02-14 00:44:49,990 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000019:	mDiffFit
2018-02-14 00:44:49,999 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000010:	mDiffFit
2018-02-14 00:44:50,007 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000012:	mDiffFit
2018-02-14 00:44:50,189 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000003 is now completed.
2018-02-14 00:44:50,189 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000011:	mDiffFit
2018-02-14 00:44:50,196 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000013:	mDiffFit
2018-02-14 00:44:50,205 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000014:	mDiffFit
2018-02-14 00:44:50,496 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000009 is now completed.
2018-02-14 00:44:50,846 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000020	mDiffFit
2018-02-14 00:44:50,861 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000016	mDiffFit
2018-02-14 00:44:50,865 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000015 is now completed.
2018-02-14 00:44:50,887 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000018 is now completed.
2018-02-14 00:44:51,018 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000017 is now completed.
2018-02-14 00:44:51,434 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000014	mDiffFit
2018-02-14 00:44:51,885 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000011	mDiffFit
2018-02-14 00:44:51,929 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000013	mDiffFit
2018-02-14 00:44:52,024 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000016 is now completed.
2018-02-14 00:44:52,094 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000020 is now completed.
2018-02-14 00:44:52,912 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000010	mDiffFit
2018-02-14 00:44:52,937 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000019	mDiffFit
2018-02-14 00:44:52,987 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000013 is now completed.
2018-02-14 00:44:53,083 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000011 is now completed.
2018-02-14 00:44:53,095 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000014 is now completed.
2018-02-14 00:44:53,475 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000012	mDiffFit
2018-02-14 00:44:53,977 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000010 is now completed.
2018-02-14 00:44:54,709 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000019 is now completed.
2018-02-14 00:44:55,454 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000012 is now completed.
2018-02-14 00:44:55,454 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000022:	mConcatFit
2018-02-14 00:44:55,545 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000022	mConcatFit
2018-02-14 00:44:58,092 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000022 is now completed.
2018-02-14 00:44:58,092 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000023:	mBgModel
2018-02-14 00:44:58,407 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000023	mBgModel
2018-02-14 00:45:03,455 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000023 is now completed.
2018-02-14 00:45:03,456 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000028:	mBackground
2018-02-14 00:45:03,470 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000027:	mBackground
2018-02-14 00:45:03,476 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000029:	mBackground
2018-02-14 00:45:03,482 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000031:	mBackground
2018-02-14 00:45:03,489 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000030:	mBackground
2018-02-14 00:45:03,495 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000024:	mBackground
2018-02-14 00:45:03,501 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000026:	mBackground
2018-02-14 00:45:03,508 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000025:	mBackground
2018-02-14 00:45:06,449 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000025	mBackground
2018-02-14 00:45:06,455 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000029	mBackground
2018-02-14 00:45:07,005 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000028	mBackground
2018-02-14 00:45:08,474 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000031	mBackground
2018-02-14 00:45:08,504 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000027	mBackground
2018-02-14 00:45:08,703 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000024	mBackground
2018-02-14 00:45:09,269 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000028 is now completed.
2018-02-14 00:45:09,376 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000030	mBackground
2018-02-14 00:45:09,470 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000026	mBackground
2018-02-14 00:45:09,550 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000025 is now completed.
2018-02-14 00:45:09,870 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000029 is now completed.
2018-02-14 00:45:09,883 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000027 is now completed.
2018-02-14 00:45:10,663 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000031 is now completed.
2018-02-14 00:45:10,746 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000030 is now completed.
2018-02-14 00:45:10,765 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000024 is now completed.
2018-02-14 00:45:10,783 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000026 is now completed.
2018-02-14 00:45:10,784 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000032:	mImgtbl
2018-02-14 00:45:11,107 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000032	mImgtbl
2018-02-14 00:45:13,158 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000032 is now completed.
2018-02-14 00:45:13,160 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000033:	mAdd
2018-02-14 00:45:14,779 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000033	mAdd
2018-02-14 00:45:18,543 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000033 is now completed.
2018-02-14 00:45:18,543 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000034:	mShrink
2018-02-14 00:45:20,042 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000034	mShrink
2018-02-14 00:45:21,059 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000034 is now completed.
2018-02-14 00:45:21,059 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000035:	mJPEG
2018-02-14 00:45:22,147 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000035	mJPEG
2018-02-14 00:45:23,798 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000035 is now completed.
2018-02-14 00:45:23,807 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Workflow is now completed.


Total execution time: 45 seconds.
~~~~

# Lambda Execution

To execute the workflow in local mode, set localExec=false in config.properties.

~~~~
jobStream=dewev3
jobTopic=dewev3_jobs
longQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-job
ackQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-ack
localExec=false
localPerc=0
cleanUp=true
~~~~

Run the workflow scheduler with the following command:

~~~~
cd DEWE.v3
java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler <your_bucket_name> Montage_0.10
~~~~

Look at the command output, net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 is now gone because the jobs are executed by the Lambda function.

~~~~
ubuntu@ip-10-0-0-76:~/DEWE.v3$ java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler usyd.qyjohn.net Montage_0.10
2018-02-14 00:58:13,181 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Parsing workflow definitions...
2018-02-14 00:58:13,479 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflow -  The workflow does not long-running job definition long.xml.
2018-02-14 00:58:13,880 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Begin workflow execution.
2018-02-14 00:58:13,883 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000002:	mProjectPP
2018-02-14 00:58:14,071 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000001:	mProjectPP
2018-02-14 00:58:14,085 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000004:	mProjectPP
2018-02-14 00:58:14,094 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000003:	mProjectPP
2018-02-14 00:58:14,104 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000006:	mProjectPP
2018-02-14 00:58:14,116 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000005:	mProjectPP
2018-02-14 00:58:14,127 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000008:	mProjectPP
2018-02-14 00:58:14,138 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000007:	mProjectPP
2018-02-14 00:58:47,824 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000004 is now completed.
2018-02-14 00:58:47,842 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000003 is now completed.
2018-02-14 00:58:47,870 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000007 is now completed.
2018-02-14 00:58:47,871 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000016:	mDiffFit
2018-02-14 00:58:47,933 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000014:	mDiffFit
2018-02-14 00:58:49,740 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000002 is now completed.
2018-02-14 00:58:49,740 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000011:	mDiffFit
2018-02-14 00:58:49,751 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000012:	mDiffFit
2018-02-14 00:58:49,883 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000001 is now completed.
2018-02-14 00:58:49,883 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000009:	mDiffFit
2018-02-14 00:58:49,893 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000010:	mDiffFit
2018-02-14 00:58:49,920 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000005 is now completed.
2018-02-14 00:58:49,920 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000019:	mDiffFit
2018-02-14 00:58:49,931 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000013:	mDiffFit
2018-02-14 00:58:49,941 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000015:	mDiffFit
2018-02-14 00:58:49,965 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000008 is now completed.
2018-02-14 00:58:49,965 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000017:	mDiffFit
2018-02-14 00:58:49,976 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000020:	mDiffFit
2018-02-14 00:58:50,005 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000006 is now completed.
2018-02-14 00:58:50,006 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000018:	mDiffFit
2018-02-14 00:58:50,015 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000021:	mDiffFit
2018-02-14 00:58:52,783 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000014 is now completed.
2018-02-14 00:58:52,799 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000016 is now completed.
2018-02-14 00:58:55,444 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000013 is now completed.
2018-02-14 00:58:55,461 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000011 is now completed.
2018-02-14 00:58:55,491 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000017 is now completed.
2018-02-14 00:58:55,511 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000020 is now completed.
2018-02-14 00:58:56,181 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000015 is now completed.
2018-02-14 00:58:56,194 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000010 is now completed.
2018-02-14 00:58:56,205 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000009 is now completed.
2018-02-14 00:58:56,219 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000012 is now completed.
2018-02-14 00:58:56,286 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000019 is now completed.
2018-02-14 00:58:59,856 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000018 is now completed.
2018-02-14 00:59:00,176 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000021 is now completed.
2018-02-14 00:59:00,176 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000022:	mConcatFit
2018-02-14 00:59:02,625 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000022 is now completed.
2018-02-14 00:59:02,625 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000023:	mBgModel
2018-02-14 00:59:08,317 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000023 is now completed.
2018-02-14 00:59:08,317 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000028:	mBackground
2018-02-14 00:59:08,328 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000027:	mBackground
2018-02-14 00:59:08,339 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000029:	mBackground
2018-02-14 00:59:08,350 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000031:	mBackground
2018-02-14 00:59:08,359 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000030:	mBackground
2018-02-14 00:59:08,369 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000024:	mBackground
2018-02-14 00:59:08,378 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000026:	mBackground
2018-02-14 00:59:08,387 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000025:	mBackground
2018-02-14 00:59:13,824 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000025 is now completed.
2018-02-14 00:59:13,837 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000026 is now completed.
2018-02-14 00:59:13,847 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000028 is now completed.
2018-02-14 00:59:13,860 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000029 is now completed.
2018-02-14 00:59:13,875 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000024 is now completed.
2018-02-14 00:59:13,889 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000030 is now completed.
2018-02-14 00:59:13,913 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000027 is now completed.
2018-02-14 00:59:13,925 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000031 is now completed.
2018-02-14 00:59:13,925 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000032:	mImgtbl
2018-02-14 00:59:15,431 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000032 is now completed.
2018-02-14 00:59:15,431 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000033:	mAdd
2018-02-14 00:59:21,146 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000033 is now completed.
2018-02-14 00:59:21,147 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000034:	mShrink
2018-02-14 00:59:23,854 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000034 is now completed.
2018-02-14 00:59:23,854 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000035:	mJPEG
2018-02-14 00:59:25,486 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000035 is now completed.
2018-02-14 00:59:25,492 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Workflow is now completed.


Total execution time: 71 seconds.
~~~~

# Hybrid Execution

To execute the workflow in hybrid mode, set localExec=false and localPerc=20 (or what ever percentage you want) in config.properties.

~~~~
jobStream=dewev3
jobTopic=dewev3_jobs
longQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-job
ackQueue=https://sqs.us-east-1.amazonaws.com/262492080304/dewev3-ack
localExec=false
localPerc=20
cleanUp=true
~~~~

Run the workflow scheduler with the following command:

~~~~
cd DEWE.v3
java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler <your_bucket_name> Montage_0.10
~~~~

Look at the command output, some of the jobs are executed by net.qyjohn.dewev3.worker.LambdaLocalExecutorV2.

~~~~
ubuntu@ip-10-0-0-76:~/DEWE.v3$ java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler usyd.qyjohn.net Montage_0.10
2018-02-14 01:00:59,575 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Parsing workflow definitions...
2018-02-14 01:00:59,996 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflow -  The workflow does not long-running job definition long.xml.
2018-02-14 01:01:00,402 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Begin workflow execution.
2018-02-14 01:01:00,403 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000002:	mProjectPP
2018-02-14 01:01:00,548 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000001:	mProjectPP
2018-02-14 01:01:00,563 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000004:	mProjectPP
2018-02-14 01:01:00,576 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000003:	mProjectPP
2018-02-14 01:01:00,587 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000006:	mProjectPP
2018-02-14 01:01:00,599 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000005:	mProjectPP
2018-02-14 01:01:00,610 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000008:	mProjectPP
2018-02-14 01:01:00,624 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000007:	mProjectPP
2018-02-14 01:01:03,767 [Thread-3] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000007	mProjectPP
2018-02-14 01:01:09,155 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000007 is now completed.
2018-02-14 01:01:10,484 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000004 is now completed.
2018-02-14 01:01:10,484 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000016:	mDiffFit
2018-02-14 01:01:10,609 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000003 is now completed.
2018-02-14 01:01:10,610 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000014:	mDiffFit
2018-02-14 01:01:10,744 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000001 is now completed.
2018-02-14 01:01:10,744 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000010:	mDiffFit
2018-02-14 01:01:10,766 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000006 is now completed.
2018-02-14 01:01:11,384 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000008 is now completed.
2018-02-14 01:01:11,384 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000017:	mDiffFit
2018-02-14 01:01:11,398 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000021:	mDiffFit
2018-02-14 01:01:11,504 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000005 is now completed.
2018-02-14 01:01:11,504 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000019:	mDiffFit
2018-02-14 01:01:11,514 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000018:	mDiffFit
2018-02-14 01:01:11,526 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000020:	mDiffFit
2018-02-14 01:01:11,534 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000013:	mDiffFit
2018-02-14 01:01:11,543 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000015:	mDiffFit
2018-02-14 01:01:11,576 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000002 is now completed.
2018-02-14 01:01:11,576 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000009:	mDiffFit
2018-02-14 01:01:11,585 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000011:	mDiffFit
2018-02-14 01:01:11,602 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000012:	mDiffFit
2018-02-14 01:01:11,772 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000021	mDiffFit
2018-02-14 01:01:12,988 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000016 is now completed.
2018-02-14 01:01:14,081 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000021 is now completed.
2018-02-14 01:01:16,217 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000010 is now completed.
2018-02-14 01:01:16,230 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000020 is now completed.
2018-02-14 01:01:16,242 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000014 is now completed.
2018-02-14 01:01:16,564 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000018 is now completed.
2018-02-14 01:01:16,583 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000012 is now completed.
2018-02-14 01:01:16,604 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000013 is now completed.
2018-02-14 01:01:17,287 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000017 is now completed.
2018-02-14 01:01:17,298 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000019 is now completed.
2018-02-14 01:01:17,311 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000015 is now completed.
2018-02-14 01:01:17,433 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000009 is now completed.
2018-02-14 01:01:17,663 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000011 is now completed.
2018-02-14 01:01:17,663 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000022:	mConcatFit
2018-02-14 01:01:20,287 [Thread-5] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000022	mConcatFit
2018-02-14 01:01:24,183 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000022 is now completed.
2018-02-14 01:01:24,184 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000023:	mBgModel
2018-02-14 01:01:29,812 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000023 is now completed.
2018-02-14 01:01:29,813 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000028:	mBackground
2018-02-14 01:01:29,830 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000027:	mBackground
2018-02-14 01:01:29,839 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000029:	mBackground
2018-02-14 01:01:29,847 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000031:	mBackground
2018-02-14 01:01:29,855 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000030:	mBackground
2018-02-14 01:01:29,870 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000024:	mBackground
2018-02-14 01:01:29,878 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000026:	mBackground
2018-02-14 01:01:29,887 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000025:	mBackground
2018-02-14 01:01:31,384 [Thread-4] INFO  net.qyjohn.dewev3.worker.LambdaLocalExecutorV2 -  ID000030	mBackground
2018-02-14 01:01:35,380 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000030 is now completed.
2018-02-14 01:01:35,400 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000031 is now completed.
2018-02-14 01:01:35,417 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000028 is now completed.
2018-02-14 01:01:35,432 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000024 is now completed.
2018-02-14 01:01:35,445 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000029 is now completed.
2018-02-14 01:01:35,459 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000026 is now completed.
2018-02-14 01:01:35,482 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000027 is now completed.
2018-02-14 01:01:35,508 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000025 is now completed.
2018-02-14 01:01:35,508 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000032:	mImgtbl
2018-02-14 01:01:37,272 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000032 is now completed.
2018-02-14 01:01:37,273 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000033:	mAdd
2018-02-14 01:01:43,017 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000033 is now completed.
2018-02-14 01:01:43,017 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000034:	mShrink
2018-02-14 01:01:45,957 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000034 is now completed.
2018-02-14 01:01:45,957 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Dispatching ID000035:	mJPEG
2018-02-14 01:01:48,530 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  ID000035 is now completed.
2018-02-14 01:01:48,539 [main] INFO  net.qyjohn.dewev3.manager.LambdaWorkflowScheduler -  Workflow is now completed.


Total execution time: 48 seconds.
~~~~