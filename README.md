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

![](./img/Screenshot%202025-10-07%20155916.png)


#### Set up an Auto Scaling Group in public subnets.

![](./img/Screenshot%202025-10-07%20155954.png)

#### Deploy an Internet-Facing Application Load Balancer to distribute traffic.

![](./img/Screenshot%202025-10-07%20160032.png)

![](./img/Screenshot%202025-10-07%20160014.png)


