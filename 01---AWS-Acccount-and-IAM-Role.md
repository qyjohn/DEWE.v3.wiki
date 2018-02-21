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
