# Project Title

Distributed Batch Processing with the Producer/Consumer Model

# Project Description

The Producer/Consumer pattern is one of the most commonly used programming model in distributed systems. In short, producer is the component producing jobs (tasks) to be executed, the consumer is the component executing the jobs (tasks), with a job queue sitting between the producer and consumer. In the simplest case, one or more producer nodes sends jobs to the same queue, while one or more consumer nodes polls the job queue for jobs to execute.

In this project, we use DEWE.v3 as an example of such a system. DEWE.v3 is a Distributed Elastic Workflow Execution engine developed in Java. In DEWE.v3, the producer is the workflow scheduler (LambdaWorkflowScheduler.java), the consumer can be the local job handler (LambdaLocalWorkerV2.java) or the Lambda job handler (LambdaHandlerBase.java), while the job queue is an Amazon SQS queue. There are several different implementations of the local and Lambda job handlers in the repository. 

Please try to run the 0.10-degree Montage workflow with all four execution modes: local execution mode, cluster execution mode, Lambda execution mode, and hybrid execution mode. Observe the behaviour of each execution mode to understand how they work. Currently, DEWE.v3 uses Amazon S3 as the central storage. In this project, you will modify the source code of DEWE.v3 to use your own storage option.

# Project Deliverables

DEWE.v3 uses Amazon S3 as the central storage. When the job handler runs a job, it download the necessary input files (including binaries and data) from S3 to its local disk, execute the binary to process the data, then uploads the output files back to S3. There are many other storage options available, including shared file system (for example, NFS), FTP, Google Cloud Storage, etc. What you need to do is to modify the file download/upload methods in the job handlers to use a different storage option. We recommend that you do so with the following steps:

* Choose your own storage option. Upload the 0.10-degree Montage workflow to your storage.

* Run the 0.10-degree Montage workflow in local execution mode. Modify the file download/upload methods in LambdaLocalWorkerV2.java to use the storage option you choose.

* Run the 0.10-degree Montage workflow in cluster execution mode to see whether it still works. 

* Run the 0.10-degree Montage workflow in Lambda execution mode. Modify the file download/upload method in LambdaHandlerBase.java to use the storage option you choose.

* Run the 0.10-degree Montage workflow in hybrid execution mode to see whether it still works.

# Technical Skills Required

* Java programming language

* Producer/Consumer programming model

* Data transfer over network

# References

* Qingye Jiang, Young Choon Lee, Albert Y. Zomaya, “Serverless Execution of Scientific Workflows”, The 15th International Conference on Service-Oriented Computing (ICSOC 2017), 2017.11, Malaga, Spain, 2017.11

* [The Java Tutorial](https://docs.oracle.com/javase/tutorial/)

* [Scalable Batch Processing](https://github.com/qyjohn/AWS_Tutorials/wiki/109.-Scalable-Batch-Processing)

* [AWS Lambda Function Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)

