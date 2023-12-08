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
