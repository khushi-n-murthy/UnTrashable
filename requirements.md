# Requirements Specification: BinGo Bengaluru

# 1. Functional Requirements (FR)


## 1.1 Citizen Module

- **FR 1.1.1:** Live Tracking: Users shall be able to track the real-time location of assigned garbage trucks via an interactive map powered by Amazon Location Service.
- **FR 1.1.2:** Proximity Alerts: The system shall send push notifications via Amazon SNS when a truck is within 200m of the user's registered location.
- **FR 1.1.3:** AI-Validated Reporting: Users shall upload geo-tagged images of garbage. The system must use Amazon Rekognition to validate if the image contains actual waste before creating a ticket.
- **FR 1.1.4:** Civic Leaderboard: A gamified "Green Points" system shall track user contributions, with data stored in Amazon DynamoDB for real-time updates.

## 1.2 Cleaner & Fleet Module

- **FR 1.2.1:** Intelligent Routing: Drivers shall receive optimized navigation paths using Amazon Location Service, adjusted for traffic and high-priority hotspots.
- **FR 1.2.2:** Proof of Work (Before/After): Cleaners must upload images of the site before and after cleaning. The system shall use Amazon Rekognition to verify the resolution.
- **FR 1.2.3:** Virtual "Waste Stops": The app shall guide drivers to predefined 100m grid collection points to improve collection speed.

## 1.3 Administrative & Analytics Module

- **FR 1.3.1:** Cleanliness Heatmap: An admin dashboard shall display real-time garbage density and truck compliance scores using Amazon Athena and QuickSight.
- **FR 1.3.2:** Predictive Maintenance: The system shall use Amazon SageMaker to predict waste overflow based on historical trends and festival seasons.
- **FR 1.3.3:** Role-Based Access: Management of citizens, cleaners, and admins shall be handled securely through Amazon Cognito.

# 2. Non-Functional Requirements (NFR)

## 2.1 Performance
- **NFR 2.1.1:** Tracking Latency: GPS coordinates for trucks must update in the UI with less than 5 seconds of latency.
- NFR **2.1.2:** Image Validation: AI verification of reported garbage must be completed within 3 seconds using Serverless Lambda functions.


## 2.2 Scalability & Availability
- **NFR 2.2.1:** Concurrent Users: The system must support 100,000 concurrent users using AWS Auto Scaling and Fargate.
- **NFR 2.2.2:** Uptime: The platform shall ensure 99.9% availability by utilizing Multi-AZ deployment.

## 2.3 Security & Privacy
- **NFR 2.3.1:** Data Protection: All PII and geo-data must be encrypted at rest via AWS KMS and in transit via TLS 1.3.
- **NFR 2.3.2:** Authentication: Mandatory MFA for Administrative and Cleaner accounts via Amazon Cognito.