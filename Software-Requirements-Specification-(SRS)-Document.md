# Introduction

## Purpose

This Software Requirements Specification (SRS) document provides a detailed overview of the IE Bank MVP (Minimum Viable Product), a fin-tech application designed to offer innovative digital banking experiences to customers. The purpose of this document is to outline the specifications and guidelines for the design, development, and deployment of the banking application, ensuring alignment with the defined business requirements and user needs.

## Scope

The IE Bank MVP will provide a secure and user-friendly platform for customers to manage bank accounts, execute fund transfers, pay bills, and access various financial services online. This document covers the MVP phase, which will establish the core functionality required to launch the application into production with a focus on reliability, security, and user engagement.

## Definitions, Acronyms, and Abbreviations

- MVP: Minimum Viable Product
- CI/CD: Continuous Integration/Continuous Deployment
- SRE: Site Reliability Engineering
- API: Application Programming Interface
- IAM: Identity and Access Management
- SAST: Static Application Security Testing
- DAST: Dynamic Application Security Testing
- OKR: Objectives and Key Results
- ER Diagram: Entity-Relationship Diagram
- UAT: User Acceptance Testing
- HTTPS: HyperText Transfer Protocol Secure
- CSRF: Cross-Site Request Forgery
- SSL/TLS: Secure Sockets Layer/Transport Layer Security

## References

- OPENSSF Guidelines
- CODESAFE Standards
- Azure Best Practices Documentation
- Agile Scrum Methodology Framework
- IE Bank Business and Technical Requirements Documents
- Previous iteration feedback from the IE Bank Business Analysts

# Overview

The SRS is organized into the following main sections:

1. Overall Description
2. System Features and Requirements
3. Data Model and Database Design
4. System Architecture
5. Security and Compliance
6. Deployment and Operations
7. Quality Assurance
8. Monitoring and Logging
9. Appendices, including User Stories and OKRs

This document serves as the definitive source of requirements for all stakeholders, including the development team, project managers, and business analysts, ensuring a unified understanding of the MVP's objectives.

## Overall Description

### Product Perspective

IE Bank's MVP is part of an ambitious initiative to position the bank as a leader in digital banking services. The application is an independent product but is designed to integrate seamlessly with IE Bank's existing suite of financial services. The MVP will serve as the cornerstone for future expansion, with functionalities and services slated for subsequent rollouts.

### Product Functions

The MVP will enable users to:

- Log in securely to their banking portal.
- View and manage personal account details.
- Execute and receive fund transfers.
- Add and manage sub-accounts.
- Administer bank users (admin functionality).

### User Classes and Characteristics

- Admin Users: Have full access to the user management portal for administrative tasks such as creating and managing bank users.
- Bank Users: Customers who use the portal to conduct banking transactions and manage their accounts.
- Developers and Maintainers: Internal users who will maintain the system and update it with new features.

### Operating Environment

The application will be cloud-based, primarily hosted on Azure, ensuring scalability and reliability. It will support major web browsers and is designed to be responsive to various devices.

### Design and Implementation Constraints

The application will adhere to the following constraints:

- Use Azure cloud services for hosting and operations.
- The user interface will prioritize functionality over aesthetic design.
- Authentication will be basic, utilizing username and password without advanced security measures like biometrics or OAuth in the MVP phase.

### User Documentation

User documentation will include:

- A comprehensive help guide for end-users.
- System administration manuals for Admin Users.
- API documentation for developers.

### Assumptions and Dependencies

- The product's successful operation depends on the availability and reliability of Azure cloud services.
- User adoption is predicated on the successful migration from traditional banking channels to the digital platform provided by the MVP.
- The development timeline is based on the assumption that the necessary Azure cloud infrastructure is available and properly configured.

### Product Evolution

The MVP is designed to be the first step in an iterative development process. Future versions will include:

- Enhanced security features like multi-factor authentication.
- A more refined user interface with advanced UX/UI elements.
- Integration with other financial services and tools.

This overall description provides a snapshot of the banking application MVP's role, capabilities, user base, and operational context, setting the stage for the detailed functional and non-functional requirements that will follow.

## System Features and Requirements

This section delineates the specific functionalities and requirements that the banking application MVP will offer, categorized into functional and non-functional requirements.

### Functional Requirements

1. User Management Portal

   - FR1.1 Admin User Creation: On initial application launch, an admin user with default credentials is created.
   - FR1.2 User View: Admins can view a list of all bank users, their account statuses, and associated details.
   - FR1.3 User Creation: Admins can create new user profiles with unique identifiers and associated bank accounts.
   - FR1.4 User Update: Admins have the ability to update bank user information as required.
   - FR1.5 User Deletion: Admins can delete user profiles, adhering to data retention and deletion policies.

2. User Login System

   - FR2.1 Login Authentication: Users and admins must authenticate with a username and password to access respective portals.
   - FR2.2 Session Management: Upon successful login, the system will manage user sessions with appropriate timeouts for security.
   - FR2.3 Credential Encryption: The system will encrypt and securely store user credentials in the database.

3. Account Management

   - FR3.1 Account Overview: Users can view a summary of their account details, including balance and recent transactions.
   - FR3.2 Account Update: Users have the ability to update their personal details linked with their bank accounts.

4. Fund Transfer Feature

   - FR4.1 Transfer Initiation: Users can initiate a fund transfer to other accounts within the bank.
   - FR4.2 Transfer Validation: The system will validate transfer details including recipient account and transfer amount.
   - FR4.3 Transfer Execution: Upon validation, the system will execute the transfer and update account balances accordingly.

5. Sub-Account Management

   - FR5.1 Sub-Account Visualization: Users can view all associated sub-accounts.
   - FR5.2 Sub-Account Creation: Users can add sub-accounts with specified details.
   - FR5.3 Sub-Account Modification: Users can modify details of existing sub-accounts.
   - FR5.4 Sub-Account Deletion: Users can delete sub-accounts, with the main account remaining undeletable.

### Non-Functional Requirements

1. Security

   - NFR1.1 Data Encryption: All data in transit and at rest will be encrypted using industry-standard protocols.
   - NFR1.2 CSRF Protection: The system will implement CSRF tokens in all forms to protect against CSRF attacks.
   - NFR1.3 Security Audits: Regular security audits will be conducted to ensure the application's integrity.

2. Reliability

   - NFR2.1 Uptime Guarantee: The application will aim for 99.99% uptime.
   - NFR2.2 Data Backups: Regular data backups will be conducted to prevent data loss.
   - NFR2.3 Failover Processes: Automated failover processes will be in place to minimize service disruption.

3. Performance

   - NFR3.1 Load Handling: The system will be capable of handling a predefined number of concurrent users without performance degradation.
   - NFR3.2 Response Time: The system will aim for a maximum response time of 2 seconds for any transaction under normal load conditions.

4. Usability

   - NFR4.1 Intuitive Interface: The user interface will be intuitive and easy to navigate for all user classes.
   - NFR4.2 Accessibility: The application will adhere to accessibility standards to ensure usability for users with disabilities.

5. Compliance

   - NFR5.1 Regulatory Compliance: The application will comply with all applicable financial and data protection regulations.
   - NFR5.2 Audit Trails: The system will maintain audit trails for all user and admin activities for compliance tracking.

6. Scalability

   - NFR6.1 Horizontal Scaling: The application architecture will support horizontal scaling to manage increased load.
   - NFR6.2 Resource Optimization: The system will utilize cloud resources efficiently to manage costs while maintaining performance.

7. Maintainability

   - NFR7.1 Code Maintainability: The system's code will be written to facilitate easy updates and maintenance.
   - NFR7.2 Documentation: Comprehensive documentation will be maintained for the system's architecture, codebase, and APIs.
# Data Model and Database Design

The data model and database design provide the structural foundation for storing, retrieving, and managing data within the banking application MVP. This section outlines the entity-relationship (ER) diagram, data dictionary, and database schema that support the system's functionality.

## Database ER Diagram
![dbd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/4baac93b-7651-43fe-a5f4-8263059fa15c)

The database ER diagram visually represents the relationships between the various data entities in the banking application. It includes the following key entities:

- **Users**: Represents the bank's customers and admins, with attributes including UserID, Username, Password, and Email.
- **Accounts**: Represents the bank accounts associated with users, with attributes such as AccountID, UserID (foreign key), AccountType, Balance, and CreationDate.
- **Transactions**: Represents the financial transactions of users, with attributes including TransactionID, AccountID (foreign key), Amount, TransactionType, and Timestamp.
- **Admins**: Represents the administrators of the system, with attributes such as AdminID, Username, Password, and Email.

The ER diagram ensures normalization of the database and integrity of the relationships, facilitating efficient data retrieval and consistency.

## Data Dictionary

The data dictionary provides detailed information about each entity and attribute within the database:

### Users

- **UserID (PK)**: A unique identifier for each user.
- **Username**: The user's chosen username for login purposes.
- **Password**: An encrypted hash of the user's password.
- **Email**: The user's email address for communication and password recovery.

### Accounts

- **AccountID (PK)**: A unique identifier for each bank account.
- **UserID (FK)**: The identifier that links to the account owner.
- **AccountType**: The type of account (e.g., checking, savings).
- **Balance**: The current balance of the account.
- **CreationDate**: The date the account was created.

### Transactions

- **TransactionID (PK)**: A unique identifier for each transaction.
- **AccountID (FK)**: The account from which the transaction originated.
- **Amount**: The monetary amount of the transaction.
- **TransactionType**: The type of transaction (e.g., deposit, withdrawal).
- **Timestamp**: The date and time the transaction occurred.

### Admins

- **AdminID (PK)**: A unique identifier for each administrator.
- **Username**: The admin's username for system access.
- **Password**: An encrypted hash of the admin's password.
- **Email**: The admin's email address for administrative communication.

## Database Schema

The database schema defines the structure of the tables and their relationships:

- **Users Table**: Stores all user-related data with appropriate constraints for data integrity.
- **Accounts Table**: Includes foreign key constraints to the Users table, enabling linkage between users and their accounts.
- **Transactions Table**: Captures all transactional data, with foreign keys to the Accounts table, ensuring referential integrity.
- **Admins Table**: Maintains administrative user data, segregated from regular users for enhanced security.

## Design Considerations

- **Normalization**: The database design will adhere to the third normal form to minimize redundancy and ensure data integrity.
- **Indexing**: Key attributes will be indexed to improve query performance, especially for transactional operations.
- **Concurrency**: The database will handle concurrency to ensure accurate balance updates and transaction processing.
- **Security**: Sensitive data such as passwords will be encrypted. Access to the database will be controlled via role-based permissions.

# System Architecture

The system architecture of the IE Bank MVP is designed to ensure a robust, scalable, and maintainable application environment. It encompasses the overall structure of the software components and their interrelationships, promoting system integrity and performance.

## Architectural Overview

The application follows a microservices-oriented architecture to provide modular, independently deployable services that encapsulate specific business functionalities. This approach enhances the scalability and allows for continuous integration and deployment practices.

### UML Class Diagram

![UML class - devops gp](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/e8dd6e46-c5bb-4cb0-9816-e6db82d4f7bc)


The UML class diagram serves as a blueprint for the application's object-oriented design. Key components depicted in the UML class diagram include:

- **UserService**: Manages user authentication, profile details, and session management.
- **AccountService**: Handles account-related operations such as account creation, retrieval, updates, and deletion.
- **TransactionService**: Processes financial transactions, ensuring atomicity and consistency across account operations.
- **AdminService**: Facilitates administrative functions, including user management and system-wide updates.
- **Database**: Serves as the persistent storage mechanism, interfacing with the services through a well-defined data access layer.

### Sequence Diagrams

Sequence diagrams illustrate the interactions between the system components for various operations such as:

1. Admin Login
![admin login sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/f86a22f6-98cc-464c-83f9-05e3bdd95ce4)

2. User Login
![user login sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/38c886c7-8f7c-4bd5-a98e-0ef810d6cc17)

3. User View Account Details
![user view account details sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/92db928d-bfde-4096-afe4-80b6d93af181)

4. Admin View Account Details
![admin view account details sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/211d4224-f3ff-4fa0-9d1a-873c215bf944)

5. Fund Transfer
![fund transfer sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/b026d4ce-379b-4382-b86c-2a0eb59dbaa5)

6. Add Account
![add account sd](https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/c12e971e-83cb-413c-ad25-4d8d21b94e73)


These diagrams provide a step-by-step visualization of the workflows and are critical for understanding the system's runtime behavior.

### High-Level Components

- **Frontend**: The user interface layer, developed using a modern JavaScript framework, provides a responsive and accessible experience.
- **Backend Services**: A collection of stateless RESTful services that encapsulate business logic and handle client requests.
- **Data Layer**: An abstraction layer that manages communication between the services and the database, implementing data retrieval, manipulation, and persistence.
- **Authentication Service**: A dedicated service that handles user authentication, token generation, and validation.
- **API Gateway**: A single entry point for all client requests that routes requests to appropriate backend services, handles load balancing, and provides an additional layer of security.

## Design Patterns and Principles

The architecture adheres to industry-standard design patterns and principles:

- **Model-View-Controller (MVC)**: Separates the application logic from the user interface, facilitating ease of maintenance and testing.
- **Repository Pattern**: Encapsulates the logic required to access data sources, promoting a more testable and maintainable data access layer.
- **Service-Oriented Architecture (SOA)**: Enables the services to be loosely coupled and independently scalable, catering to high availability and resilience.

## System Modularity

The architecture is modular, with each service designed to perform a single function, following the Single Responsibility Principle. This modularity allows for:

- Independent Scaling: Services can be scaled based on demand for particular functionalities without affecting the entire system.
- Resilience: Failure in one service does not cascade to other parts of the system, ensuring high availability.
- Ease of Deployment: Individual services can be deployed without the need for a full system shutdown, enabling continuous delivery.

## Infrastructure as Code (IaC)

The system's infrastructure is defined and managed as code, utilizing Azure Resource Manager templates to ensure that the provisioning of cloud resources is repeatable, consistent, and version-controlled.

# Security Architecture

The security architecture of the IE Bank MVP is constructed with critical controls and practices to secure the application infrastructure and codebase. The design integrates security throughout the Continuous Integration/Continuous Deployment (CI/CD) pipeline and operational practices, reflecting the guidelines from OpenSSF and CODESAFE.

## CI/CD Security Integration

- **Linters Integration**: Ensures coding standards are met and identifies potential bugs early in the development stage.
- **Static Application Security Testing (SAST)**: Tools such as CodeQL are used for scanning the codebase for vulnerabilities during the CI process.
- **Secret Scanning**: Implemented for private repositories to detect and prevent sensitive data exposure.

## Code Review and Version Control Security

- **GitHub Protected Branches**: Enforces branch policies to maintain code integrity in the main branch, ensuring it remains stable and deployment-ready.
- **Vulnerability Reporting**: A clear process for reporting vulnerabilities, along with a documented security policy, enhances the security posture.

## Security Monitoring and Scorecards

- **OpenSSF Scorecards**: Regular checks are conducted to review the security score and potential vulnerabilities for continuous improvement.

## Dependency Management

- **GitHub's Dependabot**: Employed for scanning both direct and indirect dependencies, ensuring timely updates to mitigate security risks.

## Encryption and Key Management

- **Azure Key Vault**: Implemented to securely store and manage credentials and encryption keys, safeguarding sensitive data.

## Authentication and Access Control

- **Admin Account Security**: The admin is the sole entity responsible for creating accounts, bolstering security around user creation.
- **Future Two-Factor Authentication (2FA)**: Plans are in place to enhance login security with two-factor authentication in future iterations.

## Infrastructure Security and Compliance

- **Microsoft Defender for Cloud Apps**: Utilized to monitor security baselines for Azure services, ensuring the MVP meets industry security standards.
- **Container Security**: Azure Container Registry is safeguarded with security scanning and best practices.

## Security Best Practices Implementation

- **Encryption for PostgreSQL**: Aligns with baseline security protocols to ensure network and data encryption.
- **Security Design Strategy**: A proactive approach to infrastructure security has been taken, integrating tools and practices that align with the Microsoft Azure Well-Architected Framework. The security architecture components are an integral part of the system architecture, ensuring that security is not an afterthought but is ingrained in the development lifecycle and operational practices of the IE Bank MVP.

# Scalability and Performance

The architecture is designed to support a high volume of transactions and users. It employs load balancers, caching mechanisms, and database optimizations to ensure responsiveness and a smooth user experience.

# Security and Compliance

This section outlines the measures and protocols implemented to ensure the banking application MVP meets industry security standards and regulatory compliance requirements.

## Compliance Adherence

- **Financial and Data Regulations**: The application adheres to critical financial regulations, including GDPR for data protection and PCI DSS for secure payment processing.
- **Legal Requirements**: Compliance with legal obligations related to user data privacy and protection is strictly followed.

## Security Measures

- **Vulnerability Management**: A well-defined vulnerability disclosure policy is established, guiding the process of reporting and remediating security issues.
- **Security Baseline Monitoring**: Microsoft Defender for Cloud Apps is used for continuous monitoring against Azure's security baselines.

### Vulnerability Disclosure Strategy

#### Overview

This strategy outlines the procedures for reporting, managing, and communicating software vulnerabilities in the banking application, ensuring a responsible and effective response to security issues.

1. **Establish a Clear Reporting Process**
   - **Dedicated Channels**: Create dedicated channels for reporting vulnerabilities, such as a specific email address or a secure web form.
   - **Guidelines for Reporting**: Provide clear guidelines on how to report vulnerabilities, including the kind of information that should be included (e.g., steps to reproduce the vulnerability, potential impact).

2. **Acknowledgment of Reports**
   - **Immediate Response**: Acknowledge receipt of vulnerability reports promptly, ideally within 48 hours.
   - **Confirmation of Issue**: Confirm whether the reported issue is indeed a vulnerability.

3. **Assessment and Prioritization**
   - **Severity Assessment**: Assess the severity of the vulnerability based on factors like impact, exploitability, and affected users.
   - **Prioritization**: Prioritize the handling of the vulnerability based on its severity and potential impact.

4. **Remediation and Mitigation**
   - **Develop Fixes**: Develop patches or updates to remediate the vulnerability.
   - **Mitigation Strategies**: Provide temporary mitigation strategies to users if the immediate fix is not feasible.

5. **Communication Plan**
   - **Internal Communication**: Keep internal teams informed about the vulnerability and the steps being taken.
   - **External Communication**: Prepare to communicate with users and stakeholders. Be transparent about the issue and the steps being taken to address it.

6. **Release and Disclosure**
   - **Patch Release**: Release the patch/update in a timely manner.
   - **Public Disclosure**: After the patch release, publicly disclose the vulnerability details responsibly, respecting any agreed embargo periods with the reporter.

7. **Feedback Loop**
   - **Feedback from Reporter**: Keep the reporter in the loop about the resolution process and get their feedback, particularly before public disclosure.
   - **Lessons Learned**: After resolving the issue, review the handling of the vulnerability to identify lessons learned and improve the process.

8. **Documentation and Tracking**
   - **Vulnerability Tracking**: Maintain records of reported vulnerabilities, actions taken, and outcomes.
   - **Policy Documentation**: Publicly document your vulnerability disclosure policy to inform users and potential reporters.

9. **Legal and Regulatory Compliance**
   - **Compliance Considerations**: Ensure that the disclosure process complies with relevant laws and regulations.
   - **Responsible Disclosure**: Follow principles of responsible disclosure, giving yourself time to fix the issue before it is publicly known, while being transparent with users.

10. **Community Engagement**
    - **Engagement with Security Community**: Maintain an open line of communication with the security community. Consider participating in platforms like HackerOne or Bugcrowd for broader engagement.


## Secure Development Lifecycle

- **Code Review and Integrity**: Enforced through GitHub protected branches, ensuring the main branch remains stable and secure.
- **Security Tooling**: Integration of OpenSSF scorecards and Dependabot for constant security and dependency checks within the CI/CD pipeline.

## Key Management and Data Encryption

- **Azure Key Vault**: Implemented to manage encryption keys and sensitive credentials securely.
- **Encryption Protocols**: Ensures encryption of data at rest in PostgreSQL and in transit, aligning with the baseline security protocols.

## Training and Awareness

- **Security Training**: Regular sessions for developers on secure coding practices and the latest security threats.
- **Incident Response**: A comprehensive plan is in place for timely response to security incidents, with clear communication channels for internal and external stakeholders.

## Continuous Security Assessment

- **Periodic Audits**: Regular audits to assess compliance with security standards and identify areas for improvement.
- **Feedback Mechanisms**: Systems for capturing security feedback from users and incorporating it into the security enhancement cycle.

# Deployment and Operations

The Deployment and Operations framework for the IE Bank MVP outlines a strategic approach leveraging automated workflows to ensure a smooth, reliable, and efficient path from development to production.

## CI/CD Pipeline

### Automated Workflows

Utilizing GitHub Actions, the CI/CD pipeline automates the build and deployment process, with clearly defined stages for each environment.

- **Build Stage**: The initial stage compiles the application and prepares it for deployment, validating that the codebase is in a deployable state.

- **Development Deployment (deploy-dev)**: This stage deploys the build to a development environment, allowing for internal testing and validation. Error handling is evident, as seen by the 'InvalidTemplateDeployment' error, which prevents the pipeline from moving forward in case of a deployment issue.

- **User Acceptance Testing Deployment (deploy-uat)**: Post-successful development deployment, the application is deployed to the UAT environment for further testing that mimics real-world usage without affecting the production users.

- **Production Deployment (deploy-prod)**: The final stage, which deploys the application to the production environment, is designed to execute after successful validation in the UAT stage, ensuring that only thoroughly tested code is released to end-users.

### Progressive Deployment Strategy

- **Sequential Promotion**: The application code is progressively promoted through the environments—development, UAT, and production—enabling rigorous testing and validation at each step.

- **Error Detection and Handling**: The pipeline is configured to halt deployments upon encountering errors, protecting the subsequent environments and ultimately the production system from unstable releases.

## Environment Configuration and Management

- **Isolated Environments**: Each environment is configured to operate independently, ensuring that development activities do not interfere with production services.

- **Configuration Validation**: The deployment templates and configurations are subject to validation checks, as reflected by the 'InvalidTemplateDeployment' error, which indicates proactive measures to ensure environment stability.

## Operational Practices

- **Monitoring and Alerts**: Implementation of monitoring tools to track the health and performance of the application across all environments, with alerts configured for any deployment failures or application issues.

- **Rollback Mechanisms**: In case of deployment failures, the pipeline supports rollback strategies to revert to the last known stable state, ensuring service continuity for users.

# Quality Assurance

Quality assurance (QA) in the IE Bank MVP project is a systematic process designed to ensure that the product meets specific requirements of quality, reliability, and performance. Here's how QA is embedded in the project lifecycle:

## Test-Driven Development (TDD)

- **Automated Testing**: Following TDD practices, tests are written before code to define desired functionality, ensuring that all new features work as expected and regressions are quickly identified.
- **Continuous Testing**: Automated tests are run with every build in the CI pipeline, facilitating early detection of issues.

### Automated Testing Framework

- **Unit Tests**: Target individual components for correctness, with the test coverage metric ensuring a significant portion of the codebase is tested.
- **Integration Tests**: Ensure that different parts of the application work together seamlessly.
- **User Acceptance Tests (UAT)**: Validate the end-to-end workflows against user requirements in an environment that closely mimics production.

## Code Quality and Security Scans

- **Static Code Analysis**: Tools like linters and SAST (e.g., CodeQL) are integrated into the CI pipeline to review the codebase for potential security vulnerabilities and maintain coding standards.
- **Dependency Scanning**: Dependabot is used to keep dependencies up to date and secure, preventing the use of libraries with known vulnerabilities.

## Performance and Load Testing

- **Benchmarking**: Performance benchmarks are established to ensure the application can handle expected load.
- **Stress Testing**: Conducted to understand the limits of the application and identify potential points of failure under extreme conditions.

## QA Environment

- **Dedicated QA Environment**: A separate environment is maintained for QA testing that mirrors the production setup, ensuring accurate results.

## Issue Tracking and Resolution

- **Bug Tracking System**: A robust system (e.g., JIRA, GitHub Issues) is used to track, prioritize, and resolve issues identified during testing.
- **Regression Testing**: Ensures that new code changes do not adversely affect existing functionalities.

## Documentation and Traceability

- **Test Case Documentation**: All test cases are documented, providing a clear trace from requirements to test cases to implementation.
- **Release Notes**: Detailed release notes accompany each deployment, outlining new features, bug fixes, and known issues.

## Quality Metrics and Reporting

- **Quality Metrics**: Key performance indicators (KPIs) such as defect density, test pass rate, and code coverage are tracked and reported.
- **Quality Reports**: Regular QA reports are provided to stakeholders, offering insights into the quality status and progress.

## Continuous Improvement

- **Feedback Loops**: Customer feedback is incorporated into the QA process, ensuring the product evolves to meet user needs.
- **Lessons Learned**: Post-release reviews help in capturing lessons learned, which feed into continuous improvement in QA processes.

# Monitoring and Logging

In the IE Bank MVP, comprehensive monitoring and logging are essential for ensuring the stability, performance, and security of the application. These processes not only provide insights into the system's health but also facilitate quick responses to any anomalies.

## System Monitoring

- **Real-Time Observation**: Tools like Azure Monitor and Application Insights offer live tracking of application health and performance.
- **Performance Metrics**: Monitoring of system performance, including load times, error rates, and uptime to ensure the system meets performance benchmarks.
- **Alert Systems**: Configuration of alerts based on specific metrics or logs to notify the team of issues that need immediate attention.

## Log Management

- **Centralized Logging**: Using platforms like the ELK Stack or Azure Monitor Logs, logs from various services and components are centralized for easier management and analysis.
- **Log Analysis**: Regular analysis of logs to understand system behavior and identify areas for improvement.
- **Compliance and Audit Logs**: Ensuring all access and changes are logged to maintain compliance with regulatory requirements.

## Diagnostic Logging

- **Troubleshooting**: Detailed diagnostic logs are kept to assist with troubleshooting and identifying the causes of operational issues.
- **Diagnostic Metrics**: Collection of metrics related to system diagnostics to facilitate a quicker resolution to system incidents.

## Security Monitoring

- **Security Incidents**: Specialized monitoring for security incidents and potential breaches, ensuring any suspicious activity is logged and investigated.
- **Vulnerability Detection**: Continuous scanning for vulnerabilities or unusual patterns that could indicate security threats.

## Infrastructure Monitoring

- **Resource Utilization**: Monitoring of cloud resources to optimize performance and cost, ensuring infrastructure is scaling appropriately with demand.
- **Network Monitoring**: Keeping track of network performance and integrity to preemptively address connectivity issues.

## Log Retention Policy

- **Data Retention**: Logs are retained for a period defined by compliance standards and operational needs.
- **Sensitive Data Handling**: Sensitive data within logs is handled according to security policies, ensuring privacy and compliance.

## Incident Management

- **Incident Logging**: Incidents are logged with sufficient detail to facilitate thorough post-mortem analysis and continuous improvement.
- **Escalation Procedures**: Clear escalation paths are defined for incidents that require immediate action, with logs supporting the process.

## Continuous Monitoring Improvement

- **Monitoring Tools Adjustment**: Regular review and adjustment of monitoring tools and metrics to better suit evolving application needs.
- **Feedback Integration**: Incorporation of insights gained from monitoring and logging into the development cycle for ongoing application improvement.

# Appendixes

## Appendix A: User Stories

This appendix lists all user stories and their respective acceptance criteria developed for the IE Bank MVP.

### User Story 1: Admin View of Bank Users

As an admin, I want to view a list of all bank users so that I can manage their accounts effectively.

**Acceptance Criteria:**
- Admin can log in to the management portal using their credentials.
- Upon login, admin is presented with a list of all bank users.
- The list includes critical user information such as name, account number, and account status.

### User Story 2: Reliable User Operations

As a bank user, I want a reliable website so that all my information and operations work seamlessly.

**Acceptance Criteria:**
- The website has an uptime of 99.99%.
- Transactions are processed within 3 seconds.
- Users receive immediate confirmation of operations.

### User Story 3: Admin Login and Management

As an admin, I want to log in using a username and password and have default credentials provided.

**Acceptance Criteria:**
- Admin can access the login screen and use default credentials on first use.
- Admin can change default credentials after the first login.
- The system securely stores admin credentials after they have been set or changed.

### User Story 4: User Login Authentication

As a bank user, I want to log in using a username and password.

**Acceptance Criteria:**
- The login screen is accessible to the user without any prior navigation.
- Users can authenticate using their username and password.
- The system provides feedback on authentication success or failure.

### User Story 5: View Personal Bank Accounts

As a bank user, I want to access and view my own bank accounts and transactions only.

**Acceptance Criteria:**
- After logging in, users are directed to a dashboard with their accounts and recent transactions.
- Users can only view their own banking information.
- Personal banking information is displayed accurately and updated in real-time.

### User Story 6: Secure Fund Transfer

As a bank user, I want to transfer money to other bank accounts within the app.

**Acceptance Criteria:**
- Users can navigate to the fund transfer section from their account dashboard.
- Users can enter the recipient's account number and the amount to transfer.
- The system confirms the transaction and updates both accounts' balances in real-time.

## Appendix B: OKRs

This appendix defines the Objectives and Key Results for the project's strategic goals and success measurement.

### Objective 1: Enhance MVP User Experience

**Key Results:**
- Increase user engagement by 30% over the next quarter.
- Decrease average transaction time by 20%.
- Achieve a user satisfaction score of 80%.

### Objective 2: Expand User Base and Adoption

**Key Results:**
- Acquire 10,000 new registered users within four months post-MVP launch.
- Increase active user retention by 30%.
- Offer a streamlined onboarding process to facilitate user adoption.

### Objective 3: Ensure Robust Security Measures

**Key Results:**
- Reduce security incidents by 40% through the implementation of enhanced authentication and monitoring systems.
- Implement Github Advanced security to improve overall system security.

### Objective 4: Optimize Performance and Reliability

**Key Results:**
- Maintain 99.99% uptime for the MVP.
- Reduce app loading time by 25% to enhance user experience.
- Monitor system performance continuously and optimize based on insights.

### Objective 5: Constantly Release New Features

**Key Results:**
- Deploy at least one significant feature release per quarter.
- Ensure new features are tested in the UAT environment before release.
- Increase the development team's productivity by 20%.

## Appendix C: Product Vision & Mission
<img width="758" alt="Screenshot 2023-12-10 at 11 13 20 PM" src="https://github.com/marianareyesa/Team3_SoftwareDevOps/assets/102475436/2fdc17ef-406a-4231-be94-d91e61ced7b9">
