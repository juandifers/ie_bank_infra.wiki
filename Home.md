# Introduction

## Purpose
The purpose of this Software Requirements Specification (SRS) is to outline the key functional and non-functional requirements for the IE Bank web application. This document will serve as a guide for the development, testing, and deployment of new features, ensuring that the application meets the outlined business needs.

The primary goal is to enhance the user experience by introducing a homepage and adding a "country" field when creating bank accounts. Additionally, this document addresses technical debt through the introduction of unit tests, functional tests, and a branch-based workflow using GitHub flow. A User Acceptance Testing (UAT) environment will also be deployed to ensure all features are tested before moving to production.

This document focuses on:
- Adding a homepage to the web application that allows navigation to the Accounts page.
- Updating the bank account creation process to include a required "country" field.

The scope also includes improving code quality with unit and functional tests, setting up a UAT environment, and adopting GitHub flow for version control.

# Assumptions and Constraints

## Assumptions
The following assumptions are considered while developing the project:
- Users accessing the web application have valid credentials and sufficient permissions to create and manage bank accounts.
- The Azure infrastructure (including App Service, PostgreSQL database, and UAT environment) will be available and fully functional throughout the deployment process.
- GitHub will be used as the version control platform, and the GitHub flow branching strategy will be followed by all contributors.
- All environment variables and secrets (such as database credentials) are securely stored and correctly configured in the UAT and production environments.

## Constraints
The following constraints may impact the development or deployment of the project:
- **Project Deadline:** The completion and deployment of the UAT environment must align with the project timeline set by the IT director, this being the 15th of October 2024
- **Security:** Sensitive data such as user credentials and account information must be protected following industry standards for encryption and secure access.

# System Context

## Overview
The IE Bank web application is designed to enable users to create and manage bank accounts. This system allows users to interact with the backend API to perform CRUD (Create, Read, Update, Delete) operations on bank accounts. The web application is built using Vue.js for the frontend and Flask for the backend, with data persistence handled by a PostgreSQL database hosted on Azure.

## Users and Stakeholders
- **End Users**: Individuals who will use the web application to create and manage bank accounts.
- **Business Analysts**: Responsible for gathering requirements and ensuring that the application meets business needs.
- **IT Director**: Oversees the technical aspects of the project, including addressing technical debt and ensuring the system follows the organization's standards.
- **Developers**: Responsible for the development and maintenance of the application, including implementing new features, testing, and addressing technical issues.

## External Systems
- **Azure Web App Services**: The web application and backend API are hosted on Azure using App Services, which allow for scalable and secure deployment.
- **PostgreSQL Database**: A cloud-hosted PostgreSQL database is used to store user and bank account data.
- **GitHub**: The source code is managed using GitHub, following the GitHub Flow branching strategy for version control and collaboration.
- **Continuous Integration/Continuous Deployment (CI/CD)**: The deployment process is automated using GitHub Actions to build and deploy both the frontend and backend applications to the UAT environment on Azure.

# Environments Design and Release Strategy

## Environments Overview
The IE Bank web application follows a structured approach to environments which include:

- **Development (Dev)**: This environment is used by developers to build, test, and debug features. It is not publicly accessible and is primarily for internal use.
- **User Acceptance Testing (UAT)**: The UAT environment mirrors the production setup, allowing stakeholders and business analysts to validate the application before release. It is where end users and testers interact with the system to ensure that requirements are met and that the system functions as expected.

### Development Environment
- **Purpose**: Used for feature development, unit testing, and debugging.
- **Hosting**: Hosted on Azure App Services, with the frontend and backend services isolated to allow independent testing.
- **Database**: The development database is a local instance or cloud-hosted PostgreSQL database with sample data for testing.

### UAT Environment
- **Purpose**: Provides a platform for business analysts and stakeholders to perform user acceptance testing. This environment replicates production to ensure all features are validated before going live.
- **Hosting**: Deployed on Azure using a setup identical to production to ensure parity in behavior and performance.
- **Database**: Uses a PostgreSQL database with real-like data to simulate actual usage scenarios, ensuring the functionality is rigorously tested before release.

## Release Strategy

### GitHub Flow Branching Model
The development and release processes follow the **GitHub Flow** branching model. This model ensures that features are built, tested, and released in a controlled and collaborative way. Key elements include:

- **Main Branch**: The `main` branch contains stable code that is always deployable to production. Any changes to this branch are rigorously reviewed and tested.
- **Feature Branches**: Developers create feature-specific branches for new functionality. Once the feature is complete and unit tests are added, a pull request is opened for review.
- **Pull Requests**: Before any changes are merged into the `main` branch, they must go through a pull request process. Other developers review the code, and automated tests are triggered.
- **Merging**: Once the pull request is approved and all tests pass, the feature branch is merged into the `main` branch. This triggers the deployment process to UAT or production.

# Functional Requirements

The following outlines the core features and behaviors of the IE Bank web application.

## Home Page
-  The application must display a **Home Page** at the root URL with a button to access the **Accounts Page**.

## Accounts Management
-  Users must be able to create a new bank account by filling in the required fields: **Account Name**, **Currency**, and **Country**.
-  The new account data must be saved in the backend PostgreSQL database.

## Account Data Management
-  The **Accounts Page** must display all bank accounts, including **Name**, **Account Number**, **Balance**, **Currency**, **Country**, and **Status**.
-  Users must be able to edit existing account details.
-  Users must be able to delete bank accounts.

## Data Validation and Error Handling
-  The system must validate form inputs (e.g., account name, currency, country) before creating or updating an account.
-  The system must display error messages for invalid form submissions.

## User Acceptance Testing (UAT)
-  The application must be deployed in a **UAT environment** for testing before production release.
-  The system must log all major user actions (e.g., account creation, deletion) during UAT for debugging and issue tracking.

# Security Requirements

The IE Bank application must adhere to security best practices to protect sensitive data and ensure the system's integrity.

## Secure Storage of Credentials
-  Sensitive data such as **database connection strings**, **API keys**, and other credentials must be stored and managed using **Azure Environment Variables**. This practice helps avoid hardcoding sensitive information into the application codebase and ensures secure access control.

## Azure App Service Security Features
-  Enable **Azure App Service** built-in security features such as **Web Application Firewall (WAF)** to protect the application from common web vulnerabilities.
-  Integrate **Azure Active Directory (Azure AD)** for authentication and role-based access control (RBAC) to manage secure access to the web app and its backend, ensuring only authorized users can interact with sensitive resources.


## Data Backup and Recovery
- Regular backups of the PostgreSQL database must be conducted and stored securely.
- A disaster recovery plan must be in place to restore data and services in case of a system failure or attack.

# Software Modelling

The software model for the IE Bank application follows a **three-tier architecture**, consisting of the frontend, backend, and database layers. This architecture ensures scalability, maintainability, and separation of concerns, which are critical for a secure and performant web application.

## Architecture Overview

### Frontend
- The **frontend** is built using **Vue.js** and deployed to **Azure App Service**. It serves as the user interface, handling user interactions and communicating with the backend API for data operations.
- The frontend communicates with the backend using **RESTful API** requests over **HTTPS**, ensuring secure data exchange.

###  Backend
- The **backend** is developed using **Flask** (Python) and deployed to **Azure App Service** as well. It manages business logic, handles API requests, and interacts with the database.
- The backend uses **Flask-SQLAlchemy** as the ORM for handling database transactions and integrates with the PostgreSQL database for account management.

### Database
- The **database layer** consists of **Azure Database for PostgreSQL**, which stores all account-related data, including user information, account details, and the newly added **country** field.
- Data is securely accessed through the backend using **Azure Active Directory** and **PostgreSQL firewall rules**, ensuring authorized access only.

## Data Flow

1. **User Interaction**: Users interact with the frontend to perform tasks such as viewing accounts or creating new ones.
2. **API Requests**: The frontend sends **HTTP** requests to the backend API to fetch or update account data.
3. **Backend Processing**: The backend processes these requests, applies the business logic, and interacts with the PostgreSQL database to perform the necessary actions.
4. **Database Operations**: The backend communicates with the **PostgreSQL database** using SQL queries to retrieve or modify account information.
5. **Response to Frontend**: After processing the data, the backend sends the results back to the frontend, which updates the user interface accordingly.

## Class Diagram

### Account Class (Backend)
```plaintext
+---------------------------------+
|           Account               |
+---------------------------------+
| + id: Integer (PK)              |
| + name: String                  |
| + country: String               |
| + account_number: String        |
| + balance: Float                |
| + currency: String              |
| + status: String                |
| + created_at: DateTime          |
+--------------------------------------------+
| + __init__(self, name, country, currency)  |
| + save(self)                               |
+--------------------------------------------+
```

## Testing Approach
The testing approach for the IE Bank Account Management System covers multiple layers to ensure robust validation of the system:

- Unit Testing: Using pytest to test individual components, especially the Account model, in isolation.
Functional Testing: Automated tests verify the correct behavior of API endpoints, including their responses.
- Integration Testing: Focus on interactions between components such as the API, database, and frontend.
User Acceptance Testing (UAT): End-users interact with the system in a UAT environment to validate usability and ensure the system meets business requirements.
- test_create_account: Verifies that an Account object is correctly instantiated and that all required fields (name, currency, country) are properly initialized.

### Functional Tests
Automated functional testing covers the key functionalities of the system:
- Verify that the root (/) and /accounts endpoints return the expected status codes and responses.

### Account Management Tests:
- GET /accounts: Confirms that a list of accounts is returned with a 200 status code.
- POST /accounts: Ensures that creating a new account with valid data returns a 200 status code and the correct account details.
- GET /accounts/: Verifies that retrieving a specific account works as expected.
- PUT /accounts/: Tests that updating an account operates correctly.
- DELETE /accounts/: Ensures that accounts can be deleted and removed from the system.

