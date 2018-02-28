# Project Title

Distributed Batch Processing with the Producer/Consumer Model

# Project Description

The Producer/Consumer pattern is one of the most commonly used programming model in distributed systems. In short, producer is the component producing jobs (tasks) to be executed, the consumer is the component executing the jobs (tasks), with a job queue sitting between the producer and consumer. In the simplest case, one or more producer nodes sends jobs to the same queue, while one or more consumer nodes polls the job queue for jobs to execute.

In this project, we use DEWE.v3 as an example of such a system. DEWE.v3 is a Distributed Elastic Workflow Execution engine developed in Java. In DEWE.v3, the producer is the workflow scheduler (LambdaWorkflowScheduler.java), the consumer can be the local job handler (LambdaLocalWorkerV2.java) or the Lambda job handler (LambdaHandlerBase.java), while the job queue is an SQS queue. There are several different implementations of the local and Lambda job handlers in the repository. 

# Project Deliverables

# Technical Skills Required

# References

* Qingye Jiang, Young Choon Lee, Albert Y. Zomaya, “Serverless Execution of Scientific Workflows”, The 15th International Conference on Service-Oriented Computing (ICSOC 2017), 2017.11, Malaga, Spain, 2017.11

* [The Java Tutorial](https://docs.oracle.com/javase/tutorial/)

* [Scalable Batch Processing](https://github.com/qyjohn/AWS_Tutorials/wiki/109.-Scalable-Batch-Processing)

