# Introduction

This document outlines the security strategy for our MVP, focusing on implementing robust security practices across our software development lifecycle and infrastructure. It aligns with OPENSSF and CODESAFE guidelines to ensure a high standard of security.

# Continuous Integration and Security Scanning
## Tool Integration in CI Pipeline:

* Integration of linters into our CI pipeline.

* Regularly running security scans to detect vulnerabilities early: implementing codeQL and SFF scorecard workflows.

* Enabled secret scanning and dependabot in our repositories. 

## Planned Actions

### Expand CI Security Measures:

* Enhance the use of static application security testing (SAST) tools.

* Monitor and update the tools periodically for effectiveness.

# Code and Repository Management

## Implemented Measures

### GitHub Protected Branches:

* Enforced protected branches policy on GitHub, particularly for the main branch.

* Reviewed changes before merging to protected branches.

## Planned Actions

### Enhanced Review Process:

* Develop a more comprehensive review process for changes, with specific focus on security implications.

# Vulnerability Reporting and Documentation

## Planned Actions

### Vulnerability Reporting Process:

* Creation of a security policy and providing clear contacts for reporting (documented in the vulnerability reporting strategy)

# Dependency Monitoring

## Implemented Measures

### Dependency Vulnerability Monitoring:

* Enabled Dependabot on GitHub for monitoring known vulnerabilities in software dependencies.

* Plan to quickly update any vulnerable dependencies identified.

# Secrets Management

## Planned Actions

### Key Vault Implementation:

* Collaborate with infrastructure team to implement Azure Key Vault for managing secrets.

* Ensure no secrets are pushed to the repository.

# Encryption Strategy and Key Management

## Implemented Measures

### Encryption in PostgreSQL:

* Pipeline security strategy based on Microsoft Defender for Cloud (our way of monitoring security baselines).

* Implemented network and data encryption in PostgreSQL.

* Adhered to security baselines for encryption in PostgreSQL.

## Planned Actions

### Key and Certificate Management:

* Decide on a solution for managing encryption keys and certificates.

* Implement mechanisms for lifecycle management of keys and certificates.

# User Authentication

## Implemented Measures

### Current Authentication System:

* Admins are the sole creators of user accounts.

* Admin accounts are added directly to the database.

## Planned Actions

### Two-Factor Authentication:

* Plan to introduce two-factor authentication in the future for enhanced security.
