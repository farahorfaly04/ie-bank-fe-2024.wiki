## Introduction

### Product Description

The management of IE Bank Corporation has requested the IT team to enhance the bank account management system to add more functionality, enhance the developer experience, and improve the resilience of the system. The project, initially developed by the team in previous sprints, now requires upgrades to ensure compliance with the latest banking standards and to handle the expected workload more effectively.

This upgrade is necessary because the previous system:

- Does not handle the country of the customer.
- Has insufficient tests and does not cover all HTTP methods.
- Lacks code protection practices.
- Does not deploy automatically.
- Does not deploy to multiple testing environments before deploying to production.

### Key Features and Capabilities

The most important features that need to be implemented are:

- Adding a home page with links to other pages.
- Including a new field for bank account data to allow users to submit the account country when creating a new account.
- Expanding functional tests to cover all HTTP methods in the backend and adjusting the existing unit tests to fit the new requirements.
- Implementing branch protection across all repositories to prevent direct pushes to the main branch.
- Setting up deployment to multiple development and user acceptance testing (UAT) environments before production.

### Project Objectives

This project aims to implement all of the key features mentioned above, which will add extra functionality to the system, enhance the developer experience, and improve the overall resilience of the system. The system will be developed using Vue.js for the frontend and Flask (Python) for the backend, with PostgreSQL as the database. Additionally, it will be deployed to multiple environments using Azure before going live in the production environment.

### Decision to Develop Software of a Particular Type

The decision to develop this type of software stems from the need to modernize the existing bank account management system and leverage cloud-based deployment for scalability and resilience. The use of Vue.js, Flask, and PostgreSQL ensures a modular, flexible architecture that is easy to maintain, extend, and scale.

## Assumptions and Constraints

### Assumptions

The development of the project depends on the key assumption that the existing infrastructure at IE Bank Corp. will remain stable and accessible, allowing for the continuation of previous work. If the existing code contains errors or is poorly written, the progress of this project would be significantly impacted, and the project's outcomes would be developed more slowly.

Other key assumptions include:

- The packages used in the development are compatible with each other, and no major issues with dependencies will arise. It is also assumed that all third-party libraries are up to date and still supported.
- There are enough developers proficient in the necessary technologies (Vue.js, Flask, PostgreSQL) available to work on the project for its entire duration.
- The bank has the necessary resources to maintain the Azure subscription and is willing to cover the costs associated with the development and deployment resources.

### Constraints

The project is bound by the following constraints:

- **Technology Stack:** The front-end must use Vue.js (JavaScript framework), and the back-end must use Flask (Python framework). The test database will be SQLite, while the production database will use PostgreSQL.
- **Version Control and CI/CD:** Git must be used as the version control system, and GitHub must store the code. GitHub Actions must be used to deploy the project to the development and UAT environments.
- **Infrastructure:** 
  - Azure PostgreSQL Flexible Server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS).
  - Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory).
- **Budget Constraints:** The project must be budget-friendly, with minimal cost to the bank. The available budget may limit the amount of work the infrastructure can handle.
- **Timeline:** The project must be completed by the 14th of October 2024.
- **Regulatory Compliance:** The system must comply with banking industry regulations and security standards, including data privacy laws such as GDPR for customer information storage and handling.

## General System Description

### System Context

The IE Bank Account Management System allows users to manage their bank accounts through a web interface, utilizing the MVC (Model-View-Controller) architecture. The system consists of three primary components: 

- **Frontend (IE Bank Website - Azure App Service):** This is the user-facing part of the system (the view), allowing users to interact with the web application. It is responsible for displaying account data and providing an interface for performing actions.
- **Backend (IE Bank API - Azure App Service):** The backend functions as the controller, handling requests made by the frontend. When a user performs an action that triggers an HTTP request, the backend processes it by calling the API (Application Programming Interface) and executing the corresponding operation on the database.
- **Database (IE Bank Database - Azure Database for PostgreSQL):** The database represents the model, where all bank account data is stored and managed. The backend interacts with the database to perform operations such as creating or updating account information.

These components work in sync: when a user action is initiated through the view, the controller updates the model (database), and the view is updated to reflect any changes. This interconnectedness ensures that the application functions seamlessly, with the MVC architecture supporting the flow of data and logic throughout the system.

### Infrastructure Architecture Design
![Infrastructure Architecture Design](/infrastructure-architecture-design.png)

### Environments Design

The application is deployed in two environments:

1. **Development Environment:**
   - Deployed every time code is pushed to any branch.
   - The deployment process includes building the project and running tests to ensure functionality.
   - This environment is used by developers for continuous integration and testing.

2. **User Acceptance Testing (UAT) Environment:**
   - Deployed every time a pull request is made to merge changes into the main branch.
   - This environment replicates the production setup and is used for end-user testing to verify that the application meets all business requirements before going live.
   - It also includes running tests to ensure code quality and functionality.

Each environment hosts its own deployment of the frontend, backend, and database. These deployments are fully automated using **GitHub Actions**, which manage the entire pipeline from building the project to executing tests.

### Release Strategy

The release strategy for the project is structured around the two environments:

- **Development Environment:** The application is deployed to the development environment every time code is pushed to any branch. This allows continuous testing and development.
- **UAT Environment:** Deployed every time a pull request is made to merge into the main branch. The UAT environment is used for end-user testing to ensure that the application meets all required specifications and is functioning correctly before being deployed to production.

Both environments are managed via **GitHub Actions** using workflows. These workflows are triggered automatically, ensuring that each deployment is consistent, repeatable, and runs the appropriate tests to validate the application.

## Functional Requirements

### Home Page
- The home page should have links to the other pages.

### Create Account
- Users can open the web app and click on the "Create Account" button.
- Users must enter the following account details:
  1. Name
  2. Currency
  3. Country (newly added)

### Retrieve All Accounts
- The frontend can retrieve a list of all accounts.
- The list should include account details such as account number, status, country, etc.

### Retrieve Account by ID
- Users can retrieve the details of a specific account using the account number.

### Check Currency Support
- Users can view which currencies each account supports (e.g., Euro, USD) on the webpage.

### Account Balance Inquiry
- Users can check the current balance of an account.

### Check Account Status
- Users can view the current status (active/inactive) of an account on the webpage.

### Change Account Name
- Users can update the name of an existing account.

### Delete Account
- Users can delete an existing account by its unique ID.

### Outputs for Frontend
- Newly created accounts should immediately appear on the webpage.
- Account edits should be reflected on the webpage in real-time.

### Outputs for Backend
- When a GET method is sent to the API (e.g., via Postman), it should respond with a JSON file listing all accounts and their details.

### Outputs for Database
- The database should store account details, and these details should be retrievable.

### Unit Testing on Backend
- The backend functions should be tested independently using pytest.

### Functional Testing on Backend
- The API routes should be tested to ensure they are working as expected using pytest.

### Automated Building and Testing for Backend Before Deployment
- The backend should be tested every time it is built before deployment. If the tests fail, the system should not be deployed.

### Automated Building for Frontend Before Deployment
- The frontend should be tested to ensure it builds correctly and that there are no errors. If not built properly, it should not be deployed.

### Automated Provisioning of Resources in Azure
- The Azure resources should be provisioned automatically when the project is deployed using infrastructure-as-code (IaC) files inside the infrastructure repository.

### Automatic Deployment to Development Environment
- The development environment should be deployed automatically when code is pushed to any branch.

### Automatic Deployment to UAT Environment
- The UAT environment should be deployed automatically when a pull request is made to merge into the main branch.

### Branch Protection
- The main branch should have a branch protection rule that requires a pull request to merge into the main branch.

## Non-Functional Requirements

### Security
- Configure Azure App Service to enforce HTTPS and use SSL certificates, disabling insecure HTTP connections for all frontend and backend communications.
- Implement Azure Database for PostgreSQL firewall rules to restrict access to specific IP addresses.
- Set up Azure Active Directory integration for managing user authentication and authorization.
- Utilize Azure Environment Variables to securely store and manage sensitive data such as database connection strings, API keys, etc.
- Enable built-in security features, such as Web Application Firewall (WAF) and Azure AD authentication.

### Availability and Reliability
- Implement Azure Application Insights for continuous monitoring of Azure services.
- Configure Azure Monitor alerts to notify the team of issues with GitHub Actions, Azure App Services, or PostgreSQL.
- Set up auto-scaling for Azure App Services to efficiently handle traffic spikes.
- Configure Azure Database for PostgreSQL with read replicas for improved reliability.
- Use deployment slots for blue-green deployments to minimize downtime during updates.
- Regularly conduct load testing with Azure Load Testing service.
- Review Azure Advisor recommendations to optimize performance and reliability.

### Recoverability
- Ensure Azure App Services and PostgreSQL databases are easily provisioned using ARM templates or Terraform files.
- Ensure the backend can be rebuilt on a new App Service Plan if needed.
- Enable point-in-time restore for PostgreSQL to allow recovery from accidental deletion or corruption.
- Use Azure App Service deployment slots to enable quick rollbacks.
- Ensure that all resources can be redeployed quickly using GitHub Actions and Azure CLI.

### Business Continuity
- Implement data redundancy, storing copies of PostgreSQL data across multiple data centers.
- Utilize redundant systems like load balancers and failover servers to reroute traffic during system failures.
- Regularly conduct disaster recovery drills to ensure readiness.
- Establish a communication plan to inform users of service status during a disaster.
- Define clear SLAs with uptime and recovery time objectives.

### Cost Management
- **Production and UAT Environment Resources**:
  - Azure PostgreSQL Flexible Server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory).
    - Estimated cost: €25-30 per month per environment.
  - Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory).
    - Estimated cost: €13-15 per month per environment.
- Utilize Azure Reserved Instances to potentially reduce costs.
- Leverage Dev/Test pricing for non-production environments.
- Regularly review costs and set up alerts to avoid unexpected spending.
- Optimize resource usage through auto-scaling, adjusting polling intervals, and reducing data retention periods.
- **Estimated Total Costs**: €38-45 per environment per month.

### System Maintenance and Support
- Regular software updates should be scheduled to apply security patches and performance improvements.
- Implement a monitoring system to track performance metrics and error logs.
- Provide user support through a help desk or ticketing system.
- Maintain and update documentation regularly for system architecture, APIs, and user procedures.
- Establish a disaster recovery plan to ensure quick restoration of services.


## Software modelling

### Use Case and Sequential model

TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

### Entity relationship diagram

Entity: Accounts
| **Attribute Name**  | **Data Type**  | **Key**      |
|---------------------|----------------|--------------|
| id                  | int            | Primary Key  |
| name                | varchar        |              |
| account_number      | varchar        |              |
| balance             | float          |              |
| currency            | varchar        |              |
| country             | varchar        |              |
| status              | varchar        |              |
| created_at          | datetime       |              |


### Data flow diagram

```mermaid
graph TD
    A[Open Webpage] --> B[Go to Accounts Page]
    B --> C[Click on Create Account button]
    C --> D[Enter Account Name]
    D --> E[Enter Account Currency]
    E --> F[Enter Account Country]
    F --> G[Click Submit Button]
    G --> H[Account Created ✅]

    B2[Open Webpage] --> C2[Go to Accounts Page]
    C2 --> D2[Click on the Delete Button Next to Desired Account]
    D2 --> E2[Account Deleted ❌]

    B3[Open Webpage] --> C3[Go to Accounts Page]
    C3 --> D3[Click on the Edit Button Next to Desired Account]
    D3 --> E3[Enter New Value]
    E3 --> F3[Click Update Button]
    F3 --> G3[Account Edited ✅]
```


## Software Quality Assurance (SQA) Requirements

### Test Plan

#### Testing Approach

Our testing approach for the IE Bank Account Management System encompasses several layers to ensure comprehensive coverage:

- **Unit Testing**: We use pytest to test individual components, particularly the Account model, in isolation.
- **Functional Testing**: Automated tests verify the correct operation of API endpoints and their responses.
- **Integration Testing**: We test the interaction between different components of the system, such as the API and the database.
- **User Acceptance Testing (UAT)**: Real users will interact with the system in a production-like environment to validate usability and functionality.

Major testing activities include:
- Developing and maintaining automated test suites.
- Continuous integration testing on each code push.
- Regular manual testing sessions.
- Periodic security and performance testing.

**Testing Tools**:
- **pytest** for unit and functional testing.
- **GitHub Actions** for continuous integration and automated test runs.
- **Bruno** for API testing and documentation.

---

#### Tests to be Performed

Our test suite includes the following categories of tests:

- **Unit Tests**:
  - `test_create_account`: Verifies correct Account model instantiation.

- **Functional Tests**:
  - **Basic endpoint tests** (root and `/skull`).
  - **Account management tests** (GET, POST, PUT, DELETE operations).
  - **Error handling tests** (404 and 500 errors).

---

#### Detailed Explanations of Each Test

1. **Functional Testing**:
   Functional testing is implemented through a comprehensive suite of automated tests that ensure key functionalities are working correctly:
   - **Basic Endpoint Tests**:
     - Verify that the root (`/`) and `/skull` endpoints respond with the expected status codes and content.
   - **Account Management Tests**:
     - `GET /accounts`: Ensures the endpoint returns a 200 status code.
     - `POST /accounts`: Verifies account creation with valid data returns a 200 status and correct account details.
     - `GET /accounts/:id`: Checks that retrieving a specific account works correctly.
     - `PUT /accounts/:id`: Tests account update functionality.
     - `DELETE /accounts/:id`: Ensures accounts can be deleted and are removed from the list.
   - **Error Handling Tests**:
     - Tests for 404 errors on non-existent paths.
     - Verifies 500 errors for operations on non-existent accounts.
     - Checks for 500 errors when creating accounts with missing fields.

2. **Unit Testing**:
   Unit testing is employed to verify the integrity of individual components, particularly the Account model:
   - `test_create_account`: This test ensures that when a new Account is instantiated:
     - All fields (name, currency, country) are correctly initialized.
     - An `account_number` is generated.
     - The balance starts at zero.
     - The status defaults to "Active".

3. **User Acceptance Testing (UAT)**:
   - The UAT phase will involve real users interacting with the application in an environment mirroring production.
   - Users will execute tasks such as creating accounts and performing transactions.
   - The tests will assess whether the application meets user needs and expectations.
   - Any discrepancies, unexpected behaviors, or missing functionalities will be documented for resolution prior to deployment.

This approach validates usability and ensures alignment with user requirements, enhancing user satisfaction upon release.
