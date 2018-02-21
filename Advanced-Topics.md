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
cd DEWE.v3
java -cp target/dewev3-1.0-SNAPSHOT.jar:. net.qyjohn.dewev3.manager.LambdaWorkflowScheduler <your_bucket_name> Montage_0.20
~~~~