# Generating Montage Workflow Data

Run the following commands to generate a 0.20-degree Montage workflow for testing. This will create a folder Montage_0.20 with the required DAG (dag.xml) binaries (bin folder)and input data (workdir folder). If you want to generate bigger workflows, change the "0.20" in the command to a bigger number. For example, using "2.00" will generate a 2.00-degree Montage workflow.

~~~~
cd ~
generate_montage_input 0.20
ls
~~~~

Upload the test workflow to your S3 bucket:

~~~~
aws s3 cp --recursive Montage_0.20 s3://<your-bucket-name>/Montage_0.20/ --region us-east-1
~~~~

Run the following command to execute the 0.20-degree Montage workflow:

~~~~
cd ~/DEWE.v3
java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler <your_bucket_name> Montage_0.20
~~~~

# Changing the job dispatch algorithm

The source code for the job dispatch algorithm can be found in LambdaWorkflowScheduler.java under the src/main/java/net/qyjohn/dewev3/manager folder. In short, there is an initial dispatch at the very beginning in the initialDispatch() method, sending all jobs that are eligible to run to the queue. Subsequent job dispatch is handled in the setJobAsComplete(String id) method.

When you modify the source code, use the following command to compile it again:

~~~~
cd ~/DEWE.v3
mvn package
~~~~

You might be able to change the job dispatch behavior so that jobs with precedence dependencies can be grouped together. This might allow them to be processed in a single batch in the Lambda function.

# Changing the local job handler

The source code for the local job handler can be found in LambdaLocalExecutorV2.java under the src/main/java/net/qyjohn/dewev3/worker folder. When you modify the source code, use the following command to compile it again:

~~~~
cd ~/DEWE.v3
mvn package
~~~~

You might change the following aspects on the local job handler:

* Number of concurrently running threads
* Data download behavior
* Data upload behavior

# Changing the Lambda job handler

The source code for the Lambda job handler can be found in LambdaHandlerBase.java under the src/main/java/net/qyjohn/dewev3/worker folder. When you modify the source code, use the following command to compile it again:

~~~~
cd ~/DEWE.v3
mvn package
~~~~

You might change the following aspects on the Lambda job handler:

* Number of concurrently running threads
* Data download behavior
* Data upload behavior

# References

Qingye Jiang, Young Choon Lee, Albert Y. Zomaya, “Serverless Execution of Scientific Workflows”, The 15th International Conference on Service-Oriented Computing (ICSOC 2017), 2017.11, Malaga, Spain, 2017.11