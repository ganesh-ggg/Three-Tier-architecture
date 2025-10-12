# Three Tier Architecture 

# step 1 - Architecture

##### web tier - Handles all incoming user requests and serves frontend content.

#### app tier - Processes business logic, handles API requests, and communicates with the database.

#### database tier - Stores and manages persistent data for the application.

# step 2 - vpc and subnets
#### created a vpc
#### created public subnets for internet facing load balancer

#### created private subnets for app tier and database tier

![](./img/Screenshot%202025-10-07%20155607.png)

