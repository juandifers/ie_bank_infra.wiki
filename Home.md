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

# 3. System Context

## 3.1 Overview
The IE Bank web application is designed to enable users to create and manage bank accounts. This system allows users to interact with the backend API to perform CRUD (Create, Read, Update, Delete) operations on bank accounts. The web application is built using Vue.js for the frontend and Flask for the backend, with data persistence handled by a PostgreSQL database hosted on Azure.

## 3.2 Users and Stakeholders
- **End Users**: Individuals who will use the web application to create and manage bank accounts.
- **Business Analysts**: Responsible for gathering requirements and ensuring that the application meets business needs.
- **IT Director**: Oversees the technical aspects of the project, including addressing technical debt and ensuring the system follows the organization's standards.
- **Developers**: Responsible for the development and maintenance of the application, including implementing new features, testing, and addressing technical issues.

## 3.3 External Systems
- **Azure Web App Services**: The web application and backend API are hosted on Azure using App Services, which allow for scalable and secure deployment.
- **PostgreSQL Database**: A cloud-hosted PostgreSQL database is used to store user and bank account data.
- **GitHub**: The source code is managed using GitHub, following the GitHub Flow branching strategy for version control and collaboration.
- **Continuous Integration/Continuous Deployment (CI/CD)**: The deployment process is automated using GitHub Actions to build and deploy both the frontend and backend applications to the UAT environment on Azure.

## 3.4 Context Diagram

```plaintext
          +------------------+       +----------------------+
          |  End Users        |       |  Business Analysts   |
          +---------+---------+       +----------------------+
                    |                          |
                    |                          |
                    v                          v
          +----------------------+   +---------------------+
          | IE Bank Frontend      |   |  GitHub Repository  |
          | (Vue.js)              |   |  (Version Control)  |
          +---------+-------------+   +---------------------+
                    |
                    v
          +----------------------+
          |  IE Bank Backend      |
          |  (Flask API)          |
          +---------+-------------+
                    |
                    v
          +----------------------+
          |  PostgreSQL Database  |
          |  (Azure Hosted)       |
          +----------------------+


