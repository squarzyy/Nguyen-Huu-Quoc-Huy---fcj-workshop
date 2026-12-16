---
title: "Proposal"
date: 2026-11-25
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# P.M.B - Serverless mutiplayer web game with AWS services.
## A Co-op puzzle web game that player passing balls between eachothers to the basket.

### 1. Executive Summary
The P.M.B (Pass me Bro) is designed for the Headless Game team in Hanoi to launch a web version of their game for easier marketing and collect player's feedback before the official release. The game support both mutiplayer (Co-op 3 members) and single player.

### 2. Problem Statement
### What’s the Problem?
The Headless Game team needs a web version of P.M.B that players can open in a browser during the pre-release marketing period. The game needs a backend for room management and multiplayer communication, as well as persistent storage for the application data required by the game. The team also state a straightforward way to share access to the game is through shared links.

### The Solution
The game use well known technology to build and design on web with HTML5 for structure, CSS for frontend. Phaser 4 serve as a game engine run on the client's side, response for graphic render, manage game elements and Matter.js for physic engines that already bundled in Phaser. Node.js responsible for backend to run Socket.io server to mangage cycle of rooms and process internet connection.

On AWS services we are going to use Amazon S3 + Amazon CloudFront for frontend hosting which store and distribute globally static web files( HTML, JS, JSON, Phaser, sounds). Amazon API Gateway (HTTPS APIs) and AWS Lambda for room creation and invite link generation. Amazon DynamoDb for rapid NoSQL database connection. Amazon API Gateways to manage Websocket connection so players can receive data through AWS. Lastly is AWS Fargate for serverless and pay-as-you-go compute engine for in game tasks and work with Amazon Elastic Container Service.

### Benefits and Return on Investment
The web version gives players a direct way to try P.M.B without installing a native application, and gives the team a channel for pre-release testing and feedback. A link can make access easier during demonstrations and marketing activities.

Financial return and monthly savings have not yet been quantified. They should be assessed after estimating infrastructure costs and defining expected player traffic and the value of feedback to the release plan.
### 3. Solution Architecture
The architecture has two main traffic paths. For game delivery, a player’s browser sends an HTTPS request to CloudFront, which serves frontend assets from a private S3 origin using Origin Access Control (OAC). For game services, API and Socket.IO requests pass through CloudFront to the Node.js backend on EC2. The backend reads and writes application data in MongoDB Atlas, including users, rooms, and rankings.

The EC2 backend is placed in a VPC and is associated with a security group. The diagram also shows IAM, AWS Systems Manager, and Amazon CloudWatch for permissions, instance management, and monitoring. The diagram depicts one EC2 backend instance, so the initial design should be treated as a single-instance deployment until redundancy and scaling are added.

**Architecture:**
<img width="3415" height="2099" alt="AWS Architecture-P M B - AWS Architecture drawio (2)" src="https://github.com/user-attachments/assets/6f779358-b2c8-4d73-8ff6-6ac86ecd7d69" />

**End-to-end workflow:**
<img width="1242" height="418" alt="AWS Architecture-P M B - End-to-End Workflow drawio" src="https://github.com/user-attachments/assets/9c69c324-2a3f-46d2-9930-8a945d6ef8bc" />


### AWS Services Used
- **Amazon CloudFront:** Delivers frontend assets and serves as the entry point for API and Socket.IO traffic.
- **Amazon S3:** Stores the static frontend files, including HTML, CSS, JavaScript, and game assets.
- **Amazon EC2:** Runs the Node.js, Express, and Socket.IO backend.
- **Amazon VPC:** Provides the network boundary and subnets for the backend environment.
- **Internet Gateway and route table:** Provide internet routing for the VPC as configured in the diagram.
- **Security Group:** Controls network access to the EC2 backend.
- **AWS IAM:** Provides permissions for AWS resources and operations.
- **AWS Systems Manager:** Supports remote instance management.
- **Amazon CloudWatch:** Supports monitoring and operational visibility.
- **MongoDB Atlas:** External database service used for users, rooms, and ranking data; it is not an AWS service.

### Component Design
- **Game Client:** Phaser 4 web game, served to players through CloudFront from an S3 bucket.
- **Request Routing:** CloudFront forwards api and socket.io requests to the backend origin.
- **Backend:** Node.js and Express handle HTTP requests; Socket.IO manages real-time communication and room events.
- **Data Store:** MongoDB Atlas stores the application data identified in the workflow diagram.
- **Network and Operations:** The EC2 instance runs in a VPC with a security group; IAM, Systems Manager, and CloudWatch support access management and operations.

### 4. Technical Implementation
**Implementation Phases**
- **Game and Architecture Review:** Confirm gameplay scope, room rules, data requirements, and the AWS deployment design. (Mid month 2)
- **Frontend Delivery and asset creation:** Build the browser client, produce and publish static assets to S3 behind CloudFront. (Mid month 2)
- **Backend and Database Integration:** Deploy the Node.js service on EC2, configure API and Socket.IO routing, and connect MongoDB Atlas. (End month 2)
- **Integration and Release:** Test room creation, player joining, multiplayer synchronization, reconnect behavior, and the complete browser-to-backend workflow before release. (Start to mid of month 3)

**Technical Requirements**
- **Frontend:** HTML, CSS, JavaScript, Phaser 4, and Matter.js.
- **Backend:** Node.js, Express, and Socket.IO, hosted on Amazon EC2.
- **Content Delivery:** Amazon S3 and CloudFront, including the OAC configuration shown for the frontend origin.
- **Data:** MongoDB Atlas connectivity for the users, rooms, and ranking data in scope.
- **Operations:** IAM permissions, Security Group rules, Systems Manager access, and CloudWatch monitoring.
- **Deployment decisions to confirm:** EC2 instance size, backend origin configuration, database tier, backup approach, expected concurrent players, and WebSocket connection limits.

### 5. Timeline & Milestones (Pending)
**Project Timeline**
- Pre-Internship (Month 0): 1 month for planning and old station review.
- Internship (Months 1-3): 3 months.
    - Month 1: Study AWS and upgrade hardware.
    - Month 2: Design and adjust architecture.
    - Month 3: Implement, test, and launch.
- Post-Launch: Up to 1 year for research.

### 6. Budget Estimation (Pending)
You can find the budget estimation on the [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=621f38b12a1ef026842ba2ddfe46ff936ed4ab01).  
Or you can download the [Budget Estimation File](../attachments/budget_estimation.pdf).

### Infrastructure Costs (Pending)
- AWS Services:
    - AWS Lambda: $0.00/month (1,000 requests, 512 MB storage).
    - S3 Standard: $0.15/month (6 GB, 2,100 requests, 1 GB scanned).
    - Data Transfer: $0.02/month (1 GB inbound, 1 GB outbound).
    - AWS Amplify: $0.35/month (256 MB, 500 ms requests).
    - Amazon API Gateway: $0.01/month (2,000 requests).
    - AWS Glue ETL Jobs: $0.02/month (2 DPUs).
    - AWS Glue Crawlers: $0.07/month (1 crawler).
    - MQTT (IoT Core): $0.08/month (5 devices, 45,000 messages).

Total: $0.7/month, $8.40/12 months

- Hardware: $265 one-time (Raspberry Pi 5 and sensors).

### 7. Risk Assessment
#### Risk Matrix
- **Network interruptions:** Players may disconnect during a cooperative session. Add reconnect handling and define what happens to a room when a player drops.
- **Single-instance failure or overload:** The diagram shows one EC2 backend. Monitor resource use and test expected concurrent load; add redundancy or scaling if availability requirements demand it.
- **Multiplayer state inconsistency:** Delays or dropped events can cause players to see different game states. Define which game state is authoritative and test synchronization under latency.
- **Unauthorized access or abuse:** Restrict backend access through Security Groups and validate requests, room membership, and resource usage.
- **Unexpected costs:** Track EC2 runtime, CloudFront traffic, S3 storage and requests, monitoring, and MongoDB Atlas charges. Configure budget and usage alerts.
- **Database availability or data loss:** Establish a backup and recovery process appropriate to the selected MongoDB Atlas plan.

#### Mitigation Strategies (Pending)
- Network: Local storage on Raspberry Pi with Docker.
- Sensors: Regular checks and spares.
- Cost: AWS budget alerts and optimization.

#### Contingency Plans (Pending)
- Revert to manual methods if AWS fails.
- Use CloudFormation for cost-related rollbacks.

### 8. Expected Outcomes
#### Technical Improvements: 
- A browser-accessible version of P.M.B delivered through CloudFront.
- A working backend for HTTP APIs and real-time Socket.IO communication.
- Cooperative room workflows that can be tested with the intended player group size.
- Persistent storage for the agreed user, room, and ranking data.
#### Long-term Value
The web release can help the team demonstrate the game, gather player feedback before the official release, and identify gameplay or usability issues. Usage data and feedback collection should be designed explicitly; neither is detailed in the diagrams.
