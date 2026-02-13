# Design Document: BinGo Bengaluru

# 1. Tech Stack Overview

Based on the "AI for Bharat" Hackathon requirements, the solution utilizes a full-stack AWS ecosystem:

- **Mobile:** Flutter / React Native (Cross-platform).
- **Web Dashboard:** React.js hosted on Amazon S3 with CloudFront.
- **Backend:** Node.js (Express) or Python (FastAPI) running on AWS Lambda and Amazon ECS on AWS Fargate.
- **AI/ML:** Amazon Rekognition (Computer Vision), Amazon SageMaker (Predictive Analytics).
- **Database:** Amazon RDS for PostgreSQL (Relational) and Amazon DynamoDB (NoSQL).
- **Caching:** Amazon ElastiCache for Redis (Real-time GPS tracking).
- **aps:** Amazon Location Service.

# 2. System Architecture

The architecture is divided into six functional blocks to ensure modularity and high availability:

## 2.1 User & Edge
- **Amazon CloudFront:** Acts as a CDN for the Web Dashboard.
- **AWS WAF:** Protects the system from SQL injection and DDoS attacks.
- **Amazon Cognito:** Manages user identity and JWT-based authentication.

## 2.2 API & Compute
- **Amazon API Gateway:** The entry point for all REST/WebSocket requests.
- AWS Lambda: Handles event-driven logic (e.g., triggering a notification when a truck is near).
- **Amazon ECS (Fargate):** Manages long-running containerized services like the route optimization engine.
- **Amazon EventBridge:** Orchestrates communication between the reporting system and the cleaner assignment system.

## 2.3 Data & Intelligence

- **Amazon S3:** Serves as the Data Lake for storing high-resolution images of garbage piles.
- **Amazon Rekognition:** Automatically labels and classifies the type of waste (Wet/Dry/Hazardous) and validates "Before/After" completion.
- **Amazon SageMaker:** Forecasts ward-level waste generation using historical data to optimize resource allocation.
- **Amazon Athena:** Allows admins to run SQL queries directly on the S3 Data Lake for rapid auditing.

# 3. Communication & Integration

- **Amazon SNS:** Dispatches SMS and mobile push notifications for arrival alerts.
- **Amazon SQS:** Buffers incoming garbage reports to ensure the system handles high traffic surges during morning hours.
- **Amazon Location Service:** Provides the underlying map tiles, geocoding for addresses, and the routing engine for the fleet.

# 4. Management & Security
- **AWS IAM & KMS:** Ensures the "Principle of Least Privilege" and manages encryption keys.
- **AWS CodePipeline:** Automates the CI/CD process from GitHub to production.
- **Amazon CloudWatch:** Monitors system health and triggers alarms if resolution times exceed thresholds.