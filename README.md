# Supply Chain Finance (SCF) System

An enterprise-grade web application designed to support **Supply Chain Finance (SCF)** operations. This system facilitates seamless transactions and financing options for over 4,000 suppliers and 55,000 buyers across 13 countries, supporting 10+ languages.

## 🚀 Features
- **Global Scalability:** Supports multi-country and multi-language operations.
- **Automated Workflows:** Scheduled cron jobs for transaction approvals and customer onboarding.
- **Real-time Messaging:** Integrated Apache Kafka for high-performance event streaming.
- **Microservices Architecture:** Built with Spring Boot and Hibernate for modularity and maintainability.
- **Optimized Frontend:** Migrated from Angular 2 to Angular 8, reducing build times by 90%.

## 🛠️ Tech Stack
- **Backend:** Java, Spring Boot, Hibernate
- **Frontend:** Angular 8+, TypeScript
- **Database:** MySQL
- **Messaging:** Apache Kafka
- **DevOps:** Jenkins, Docker

## 📋 Key Achievements
- Reduced customer onboarding time through automated transaction approval workflows.
- Improved system scalability and message delivery performance by 30% using Kafka.
- Significantly enhanced development productivity by optimizing the Angular build process.

## 🚦 Getting Started
1. Clone the repository.
2. Configure the MySQL database connection in `application.properties`.
3. Start the Kafka broker.
4. Run the backend: `./mvnw spring-boot:run`.
5. Navigate to the `/frontend` directory, run `npm install` and `ng serve`.
