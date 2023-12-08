# UML Class Diagram
![UML class - devops gp](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/7f456ac9-28f7-457f-8b32-e2bc92f00fc9)
# Sequence Diagrams
## User Login
![user login sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/2977bd2d-0c4b-4587-97ac-d57423eecccf)
## Admin Login
![admin login sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/90ce2dc7-4382-44db-9015-6926fca32dac)
## View Account Details (User)
![user view account details sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/8e959851-4c35-4cee-81a7-eefd27a25135)
## View Account Details (Admin)
![admin view account details sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/e3eb5a5c-1165-4522-9cd7-39c835053587)
## Fund Transfer
![fund transfer sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/2eccdd5c-bae4-4394-873f-9104a0933e7d)
## Add Sub-Account
![add account sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/662708e7-d0db-48df-8d80-0e05d9f88f7e)
## Update Account Details/Delete Account
![update:delete account sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/5edc6a61-85a0-477e-a13c-d0b4f361762d)
# Database ER Diagram
![dbd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/9649a01c-4056-4c0c-ab6b-8f1ce68e2bd7)
# Design Decisions Based on 12-Factor App Principles for MVP
## 1. Codebase
* **Principle:** One codebase tracked in version control, multiple deploys.
* **Decision:** Implement a single codebase for the application, managed using Git, with separate staging and production deployments.
## 2. Dependencies
* **Principle:** Explicitly declare and isolate dependencies.
* **Decision:** All application dependencies will be declared explicitly (e.g., in a package.json file). Utilize virtual environments to isolate these dependencies during development.
## 3. Config
* **Principle:** Store configuration in the environment.
* **Decision:** Configuration values, especially sensitive ones like database credentials and API keys, will be externalized from the codebase and managed using environment variables.
## 4. Backing Services
* **Principle:** Treat backing services as attached resources.
* **Decision:** Design the application to treat all backing services (databases, caching systems, etc.) as attached resources, connecting to them via URLs or locators stored in configuration files.
## 5. Build, Release, Run
* **Principle:** Strictly separate build and run stages.
* **Decision:** Establish clear stages in the deployment pipeline, ensuring a distinct separation between the build stage (compiling code and dependencies) and the run stage (launching the application).
## 6. Processes
* **Principle:** Execute the app as one or more stateless processes.
* **Decision:** The application will be stateless. Persistence of data will be managed through stateful backing services like databases.
## 7. Port Binding
* **Principle:** Export services via port binding.
* **Decision:** The application will be self-contained, capable of binding to specified ports and accessible through them without relying on external web servers.
## 8. Concurrency
* **Principle:** Scale out via the process model.
* **Decision:** Design the application for scalability, enabling it to handle increased load by running multiple instances or processes.
## 9. Disposability
* **Principle:** Maximize robustness with fast startup and graceful shutdown.
* **Decision:** The application will be designed for rapid startup and graceful shutdown, ensuring robustness and reliability.
## 10. Dev/Prod Parity
* **Principle:** Keep development, staging, and production as similar as possible.
* **Decision:** Achieve parity between development, staging, and production environments using Docker or similar containerization technologies.
## 11. Logs
* **Principle:** Treat logs as event streams.
* **Decision:** Application logs will be treated as event streams, with no internal routing or storage concerns within the application.
## 12. Admin Processes
* **Principle:** Run admin/management tasks as one-off processes.
* **Decision:** Administrative or management tasks will be executed as one-off processes in an environment identical to the application's regular operational environment.
# Deployment Strategy for Banking Application
## Overview
The deployment strategy for the banking application is designed to ensure reliability, security, scalability, and continuous integration/continuous deployment (CI/CD). Key aspects of the strategy include:
## 1. Environment Setup
* **Development:** A local environment where developers can work on their individual features.
* **Testing:** An isolated environment where automated tests (unit, integration, etc.) are run.
* **Staging:** A production-like environment used for final testing before release. This environment is crucial for final performance and usability testing.
* **Production:** The live environment where the application is available to end-users.
## 2. CI/CD Pipeline
Implement a CI/CD pipeline using tools like Jenkins, GitLab CI/CD, or GitHub Actions.
* **Continuous Integration:** Integrate code into a shared repository frequently. Automated tests are run at this stage.
* **Continuous Deployment:** Automated deployment of the application to the production environment after successful testing in staging.
## 3. Blue-Green Deployment
Utilize blue-green deployment to reduce downtime and risk by running two identical production environments, only one of which live at any time.
* **Blue Environment:** The current live version.
* **Green Environment:** The new version to be deployed.
Once the green environment is fully tested and ready to go live, the traffic is switched from blue to green.
## 4. Rollback Strategy**
In case of any issues post-deployment, have a rollback strategy to revert to the previous stable version quickly.
## 5. Load Balancing
Use load balancers to distribute traffic evenly across servers, ensuring no single server bears too much load.
## 6. Scalability
Implement auto-scaling solutions to handle varying loads efficiently. Use cloud services like AWS Auto Scaling or Kubernetes HPA (Horizontal Pod Autoscaler).
## 7. Security
Implement SSL/TLS encryption for data in transit.
Ensure regular security audits and compliance checks are part of the deployment process.
## 8. Monitoring and Logging
Set up monitoring tools like Prometheus, Grafana, or New Relic to continuously monitor application performance and health.
Use centralized logging tools like ELK Stack or Splunk for aggregating and analyzing logs.
## 9. Database Management
Regular backups and replication of the database to ensure data integrity and availability.
Use database management practices like schema migrations handled through CI/CD pipelines.
## 10. Disaster Recovery Plan
Have a disaster recovery plan in place, including strategies for data backup, system failover, and recovery procedures.
# Environment Design for Banking Application
## Overview
The environment design is structured to support the application lifecycle from development through to production, ensuring consistency, reliability, and quality control.
## 1. Development Environment
**Purpose:** Where individual developers write and test their code.
**Characteristics:**
* Local setup on developers' machines.
* Mimics the production environment as closely as possible (consider using Docker containers).
* Includes tools for code development, debugging, and initial testing.
* Access to a version-controlled repository for code integration.
## 2. Testing Environment
**Purpose:** For running automated tests including unit, integration, and functional tests.
**Characteristics:**
* Automated test execution as part of the CI pipeline.
* Replicates the production environment to ensure accurate test results.
* Isolated from development and production to prevent side effects from testing.
## 3. Staging Environment
**Purpose:** Pre-production environment that exactly mirrors the production setup.
**Characteristics:**
* Used for final testing before deployment to production.
* Enables performance and user acceptance testing under production-like conditions.
* Essential for identifying and resolving environment-specific issues.
## 4. Production Environment
**Purpose:** Live environment accessible by end-users.
**Characteristics:**
* Highly available and scalable infrastructure.
* Strong security measures in place, including network security, data encryption, and access controls.
* Continuous monitoring for performance, errors, and security threats.
* Regular backups and a robust disaster recovery plan.
## 5. Continuous Integration and Continuous Deployment (CI/CD) Pipeline
* Integrated across all environments.
* Automates the process of testing and deploying the application.
* Ensures code is reliably built, tested, and deployed to each environment.
## 6. Configuration Management
Externalized configuration, especially for sensitive information (e.g., using environment variables).
Ensures no hard-coded configurations or sensitive information in the codebase.
## 7. Data Management
Separate databases for development, testing, staging, and production.
Ensures data integrity and security across different stages of development.
## 8. Security
Security protocols and tools consistent across all environments, with additional measures in production.
Regular security audits and compliance checks.
## 9. Monitoring and Logging
Standardized logging across all environments.
Production environment includes comprehensive monitoring and alerting systems.
# DevOps Checklist Review and Decisions for Banking Application
## 1. Source Control
**Decision:** Utilize Git for version control. Host the repository on GitHub.


**Rationale:** Ensures version tracking, collaborative development, and integration with CI/CD pipelines.
## 2. Work Item Tracking
**Decision:** Adopt tools like GitHub issues or Slack for tracking tasks, bugs, and features.


**Rationale:** Facilitates organized development, prioritization, and tracking of work items.
## 3. CI/CD Pipeline
**Decision:** Implement a CI/CD pipeline using GitHub Actions.


**Rationale:** Automates the build, test, and deployment processes, ensuring rapid and reliable delivery of updates.
## 4. Testing Strategy
**Decision:** Implement automated unit, integration, and end-to-end tests. Run tests as part of the CI pipeline.


**Rationale:** Ensures code quality, early bug detection, and reduces manual testing effort.
## 5. Deployment Strategy
**Decision:** Adopt blue-green or canary deployments for minimal downtime and safer rollouts.


**Rationale:** Enables smooth and risk-managed updates, with easy rollback options.
## 6. Infrastructure as Code (IaC)
**Decision:** Use  Azure Resource Manager to manage infrastructure.


**Rationale:** Promotes consistency, repeatability, and automated infrastructure provisioning.
## 7. Configuration Management
**Decision:** Externalize configuration, manage using Azure App Configuration or similar tools.


**Rationale:** Separates configuration from code, facilitating easier and safer changes across environments.
## 8. Monitoring and Logging
**Decision:** Implement Azure Monitor, Application Insights, or similar tools for monitoring; Azure Monitor Logs for logging.


**Rationale:** Provides insights into application performance, usage trends, and timely error detection.
## 9. Performance Tuning
**Decision:** Regularly review performance metrics and tune application and database performance accordingly.


**Rationale:** Ensures the application remains efficient and responsive under varying load conditions.
## 10. Security and Compliance
**Decision:** Conduct regular security audits, adhere to compliance standards (such as GDPR, PCI DSS).


**Rationale:** Protects sensitive data, ensures legal compliance, and builds user trust.
## 11. Disaster Recovery and Data Backup
**Decision: **Implement a comprehensive disaster recovery plan and regular data backups.


**Rationale:** Ensures data integrity and application availability in case of unforeseen incidents.
## 12. Feedback Loops
Decision: Establish mechanisms for continuous feedback from end-users and stakeholders.


Rationale: Facilitates continuous improvement and alignment with user needs and expectations.
# DevSecOps Decisions for Banking Application Using GitHub Security
## 1. Source Code Analysis
**Decision:** Integrate static application security testing (SAST) tools into the GitHub CI/CD pipeline.


**Rationale:** Automatically scan source code for vulnerabilities or bad coding practices as part of the CI process.
## 2. Dependency Scanning
**Decision:** Utilize GitHub's Dependabot or similar tools to scan dependencies for known vulnerabilities.


**Rationale:** Ensures that third-party packages and libraries are up-to-date and secure.
## 3. Secrets Management
**Decision:** Use GitHub Secrets or Azure Key Vault for managing sensitive information like API keys, credentials.


**Rationale:** Protects secrets by keeping them out of the codebase and securely managing access.
## 4. Code Review Process
**Decision:** Enforce code reviews using GitHub's pull request (PR) review system.


**Rationale:** Promotes peer review of code changes, which helps catch security issues and improves code quality.
## 5. Dynamic Application Security Testing (DAST)
**Decision:** Incorporate DAST tools to test the running application for vulnerabilities.


**Rationale:** Complements SAST by identifying security flaws in a running application.
## 6. Security Training and Awareness
**Decision:** Regularly conduct security training sessions for developers.


**Rationale:** Educates team members on secure coding practices, common vulnerabilities, and their prevention.
## 7. Incident Response Plan
**Decision:** Develop and maintain an incident response plan.


**Rationale:** Ensures preparedness for handling and recovering from security breaches or incidents.
## 8. Automated Security Testing
**Decision:** Integrate automated security testing tools within the development pipeline.


**Rationale:** Detects and alerts on security issues early in the development cycle.
## 9. Infrastructure as Code Security
**Decision:** Scan Infrastructure as Code (IaC) configurations for security issues.


**Rationale:** Prevents deployment of insecure infrastructure configurations.
## 10. Continuous Monitoring
**Decision:** Implement continuous monitoring using tools like Azure Monitor and Azure Security Center.


**Rationale:** Detects security threats and anomalies in real-time.
## 11. Compliance Scanning
**Decision:** Regularly scan and audit for compliance with security standards relevant to the banking sector.


**Rationale:** Ensures adherence to industry regulations and standards.
## 12. Penetration Testing
**Decision:** Conduct periodic penetration tests.


**Rationale:** Identifies vulnerabilities that might be missed by automated tools.