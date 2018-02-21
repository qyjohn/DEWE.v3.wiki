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