# Three Tier Architecture 

# step 1 - Architecture

##### web tier - Handles all incoming user requests and serves frontend content.

#### app tier - Processes business logic, handles API requests, and communicates with the database.

#### database tier - Stores and manages persistent data for the application.

# step 2 - vpc and subnets
#### created a vpc
#### created public subnets for internet facing load balancer

![](./img/Screenshot%202025-10-07%20155801.png)

#### created private subnets for app tier and database tier

![](./img/Screenshot%202025-10-07%20155607.png)

![](./img/Screenshot%202025-10-07%20155636.png)


#### Set up an Internet Gateway for public subnets.

![](./img/Screenshot%202025-10-07%20155728.png)

#### Configure Route Tables for proper routing.

![](./img/Screenshot%202025-10-07%20155651.png)

![](./img/Screenshot%202025-10-07%20155713.png)

## Step 3: Web Tier Setup:

#### Created a Launch Template / Custom AMI for your EC2 web servers.

![](./img/Screenshot%202025-10-07%20155936.png)



#### Set up an Auto Scaling Group in public subnets.


![](./img/Screenshot%202025-10-07%20155954.png)



#### Deploy an Internet-Facing Application Load Balancer to distribute traffic.

#### Dploy an Internal Load Balancer to distribute traffic.

![](./img/Screenshot%202025-10-07%20160032.png)

![](./img/Screenshot%202025-10-07%20160014.png)

## Step 4: Application Tier Setup:

#### launch a ec2-instance to get a ami for app tier auto scaling group

#### Connected app servers to Web Tier Load Balancer

#### Set security groups to allow traffic only from Web Tier.

![](./img/Screenshot%202025-10-07%20155954.png)


![](./img/Screenshot%202025-10-07%20160014.png)





![](./img/Screenshot%202025-10-07%20160032.png)

## Step 5: Database Tier Setup:

launched a rds in private subnet

Enable multi-AZ deployment for high availability 

![](./img/Screenshot%202025-10-07%20155828.png)



# output : 


![](./img/Screenshot%202025-10-07%20160348.png)


![](./img/Screenshot%202025-10-07%20160411.png)

![](./img/Screenshot%202025-10-07%20160529.png)


# Three-Tier Web Application (Summary):


A scalable and secure web application deployed on AWS using a three-tier architecture consisting of Web, Application, and Database layers. It utilizes Elastic Load Balancer and Auto Scaling EC2 instances for high availability and performance, Amazon RDS for reliable database management, and a VPC with public and private subnets to ensure network isolation and security through security groups