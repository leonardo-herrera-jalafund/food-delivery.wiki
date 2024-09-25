# Food Delivery App

## Members
Leonardo Alberto Herrera Rosales  
Ronaldo Mendoza Mallcu

## Plan
This project aims to develop a Delivery App using Microservices Architecture.  
Services:
* Order Service
* User Service
* Restaurant Service
* Notification Service
* Payment Service

## Technologies


## Conventions

GItflow

Main Branches
main: The main production branch. Always reflects the latest stable release.
develop: The main branch where features are integrated before being released into main. This branch should be stable.

Feature Branches
Feature branches are used for developing new features and should branch off from develop.

Format: feature/{id-number}/{short-description}
Example: feature/123/user-authentication

Bugfix Branches
Bugfix branches are used to fix bugs and should branch off from develop.
Format: bugfix/{issue-number}-{short-description}
Example: bugfix/456-fix-login-redirect

Hotfix Branches
Hotfix branches are used for critical fixes that need to go directly to production and should branch off from main.
Format: hotfix/{issue-number}-{short-description}
Example: hotfix/789-critical-payment-fix

Release Branches
Release branches are used to prepare code for production. They should branch off from develop.
Format: release/{version-number}
Example: release/1.2.0

Commit Message

Structure of a Commit Message
Header: A short summary of the changes (max 50 characters)
Body: A detailed explanation (optional, recommended max 72 characters per line)

Commit Message Format
Feature Addition: feat: {description}
Example: feat: add user authentication
Bug Fix: fix: {description}
Example: fix: resolve payment processing error
Refactoring: refactor: {description}
Example: refactor: optimize database queries
Style Changes: style: {description} (For code formatting, not affecting functionality)
Example: style: reformat CSS files
Documentation: docs: {description}
Example: docs: update API documentation
Testing: test: {description}
Example: test: add unit tests for UserService



