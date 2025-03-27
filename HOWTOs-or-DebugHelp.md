Welcome to the generic-howtos-debugs wiki!


***
#### Spot Instance on AWS
Use Spot Instances on AWS than On-Demand Instances, for saving on AWS costs. \
https://aws.amazon.com/ec2/spot/

(This can be useful if you are OK if once in a while AWS can take back your instance whenever they need some capacity. And by losing the instance, your critical data is not affected).

Steps to get a Spot Instance:
1. In your AWS EC2 Console, see under "EC2 > Instances > Spot Requests"
2. Per your need, create the "Spot Request". In there, we can select the "Manual Instance" selection and use it to add the different instance types we are interested in.
3. Create your request. AWS will create one or more instances per your request, from the pool you chose.

***
#### Issue: AWS EC2 Instance created, but cannot ssh to it.

Seeing the following error: "Failed to connect to your instance"
<img width="810" alt="AWS_EC2_FailedInstanceConnect" src="https://github.com/user-attachments/assets/ee119abc-1c47-40c0-ae00-c5dc99e23250" />

#### Solution:
1. In your AWS EC2 Console, go to the instance Summary here "EC2 > Instances > i-<instance_id>"
2. When in there, select "Security"
3. Based on the "Security Group" used by your instance, click it to view the specific rules in there
4. In there, click on "Inbound rules"
5. Edit is and change to "IPv4, ssh, TCP, 22, 0.0.0.0/0". It might not accept it, if the current default rule is being edited.
6. If so, add a new rule like above. Once it is added, you can delete the previous default rule
7. With this change, you should be able to ssh to your EC2 instance.


***


