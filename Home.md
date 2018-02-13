# Installation and Configuration

Launch an EC2 instance with an Ubuntu 16.04 AMI. SSH into the EC2 instance to install JDK, git and Maven. Then clone and build the source code.

~~~~
sudo apt-get update
sudo apt-get install git openjdk-8-jdk maven awscli
git clone https://github.com/qyjohn/DEWE.v3/
cd DEWE.v3
mvn package
~~~~

# 