# Setup and Configuration

You should be in the N. Virginia region (us-east-1) when you do this tutorial. Make sure that you have "N. Virginia" on the top-right position in your browser. If not, you can select "N. Virginia" from the drop down menu.

![us-east-1](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-09.png)

In the EC2 Console, launch an EC2 instance using the "DEWE.v3 Demo" AMI. This can be done by clicking on the "Launch Instance" blue button, then search for "DEWE.v3" in the "Community AMIs" tab. Select t2.micro as the initial instance type. You should give the EC2 instance a public IP address (Auto-assign Public IP: Enable), and associate the "dewev3" IAM Role with it (IAM role: dewev3).

![us-east-1](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-10.png)
![us-east-1](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-11.png)

When the EC2 instance enters "" state, SSH into the EC2 instance with username "ubuntu". If you do not know how to SSH into your EC2 instance, please refer to the following AWS documentation:

[Connecting to Your Linux Instance Using SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)
[Connecting to Your Linux Instance from Windows Using PuTTY](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)

Once you SSH into your ECE instance, you should be able to see the following environment. Folder **DEWE.v3** contains the DEWE.v3 workflow execution engine. Folder **Montage** contains templates for the Montage workflow. Folder **Montage_0.10** contains a 0.10-degree Montage workflow for demo purposes.

~~~~
$ echo $PATH
/home/ubuntu/bin:/home/ubuntu/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/home/ubuntu/Montage/bin:/home/ubuntu/DEWE.v3/bin:.

$ ls
DEWE.v3  Montage  Montage_0.10
~~~~

Create the Kinesis stream, SQS queues, and S3 bucket needed for your tutorial. Please note that you need to replace <your-bucket-name> with the actual bucket name you want to create. 

~~~~
aws kinesis create-stream --stream-name dewev3 --shard-count 2 --region us-east-1
aws sqs create-queue --queue-name dewev3-job --region us-east-1
aws sqs create-queue --queue-name dewev3-ack --region us-east-1
aws s3 mb s3://<your-bucket-name> --region us-east-1
~~~~

Get the SQS queue URLs using the following command. You should have something similar to the following:

~~~~
$ aws sqs list-queues --region us-east-1
{
    "QueueUrls": [
        "https://queue.amazonaws.com/xxxxxxxxxxxx/dewev3-ack", 
        "https://queue.amazonaws.com/xxxxxxxxxxxx/dewev3-job"
    ]
}
~~~~

Edit ~/DEWE.v3/bin/upload.sh, replace **331982-iad** with the actual name of your S3 bucket. If you are not familiar with Linux, you can use "pico" as your editor. [Basic Pico Commands](https://www.cs.colostate.edu/helpdocs/pico.html) provides some getting started tutorial for the pico editor. In short, you use CTRL+s to save your changes and CTRL+x to exit the editor. 

~~~~
cd ~/DEWE.v3
pico bin/upload.sh
~~~~

The updated file should look something like this:

~~~~
#!/bin/bash
aws s3 cp target/dewev3-1.0-SNAPSHOT.jar s3://<your-bucket-name>/ --region us-east-1
echo https://s3.amazonaws.com/<your-bucket-name>/dewev3-1.0-SNAPSHOT.jar
~~~~

Edit ~/DEWE.v3/config.properties, replace both **longQueue** and **ackQueue** with the results from your "aws sqs list-queues --region us-east-1" command.

~~~~
jobStream=dewev3
jobTopic=dewev3_jobs
longQueue=https://queue.amazonaws.com/137834070286/dewev3-job
ackQueue=https://queue.amazonaws.com/137834070286/dewev3-ack
localExec=true
localPerc=15
cleanUp=true
~~~~

Upload the 0.10-degree Montage workflow to your S3 bucket:

~~~~
cd ~
aws s3 cp --recursive Montage_0.10 s3://<your-bucket-name>/Montage_0.10/ --region us-east-1
~~~~

Build the DEWE.v3 workflow execution engine using the following commands. This also atutomatically uploads the JAR file to your S3 bucket - assuming that you have correctly specified your bucket name in bin/upload.sh. 

~~~~
cd DEWE.v3
mvn package
~~~~

In the Lambda console, create a Lambda function with "Java 8" runtime with "Author from Scratch". Choose "Choose an existing role" and then select "dewev3" from a list of exiting roles. Then click on "Create function" to create the Lambda function. 

![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-12.png)

In the Lambda function design UI, click on "Kinesis" from the "Designer" menu. You will see the Kinesis icon being added to the main pane, with "Configuration required" in blue. Scroll down to "Configure triggers" and select "dewev3" as the Kinesis stream, set the batch size to 10, and TRIM_HORIZON as the starting position. Then click on the "Add" button to add the trigger. After that, click on the "Save" orange button to save the changes.

![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-13.png)
![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-14.png)
![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-15.png)

In the "Function Code" panel, use the following configurations and click on the "Save" orange button again.

~~~~
Function Code: "Upload a file from S3"
Runtime: Java 8
S3 Link URL: https://s3.amazonaws.com/<your-bucket-name>/dewev3-1.0-SNAPSHOT.jar
Handler: net.qyjohn.dewev3.worker.LambdaHandlerBase::deweHandler
~~~~

![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-16.png)

In the "Basic Settings" panel, set the Memory (MB) to 1024 MB and Timeout to 5 minutes and 0 second. Click on the "Save" orange button again to save your changes.

![Function](https://s3.amazonaws.com/usyd.qyjohn.net/imgs/dewev3-aws-17.png)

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

# Cluster Execution

Launch one or more EC2 instances with the same AMI as the worker nodes. Modify config.properties on this EC2 instance so that it is the same as the previous EC2 instance (management node).

On the worker nodes, start the local job handler:

~~~~
cd ~/DEWE.v3
ubuntu@ip-10-0-0-76:~/DEWE.v3$ java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.worker.LambdaLocalWorkerV2
~~~~

Start the workflow execution from the management node. The worker nodes will be able to receive jobs for execution.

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

# Cleaning Up

When you are done with the experiments, please make sure that you delete all of the AWS resource you use to avoid further costs. This can be done by running the following scripts:

~~~~
aws s3 rm --recursive s3://<your-bucket-name> --region us-east-1
aws s3 rb s3://<your-bucket-name> --region us-east-1
aws lambda delete-function --function-name dewev3 --region us-east-1
aws kinesis delete-stream --stream-name dewev3 --region us-east-1
aws sqs delete-queue --queue-name dewev3-job --region us-east-1
aws sqs delete-queue --queue-name dewev3-ack --region us-east-1
instance=`curl http://169.254.169.254/latest/meta-data/instance-id`
aws ec2 terminate-instances --instance-id $instance --region us-east-1
~~~~

If you mess up and do not know what goes wrong, you can use this "clean up" procedure to delete everything and get started from the very beginning again.