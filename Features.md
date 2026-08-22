# JobTracker Feature Roadmap

## Status Legend

* `[ ]` Not started
* `[-]` In progress
* `[x]` Completed
* `[!]` Blocked

The features in this document must be implemented in order unless explicitly instructed otherwise.

When asked to implement the next feature, implement the first incomplete feature.

After completing a feature:

1. Mark the feature as completed.
2. Update the completion notes.
3. Add or update relevant tests.
4. Update GitHub Wiki documentation where required.
5. Do not mark a feature as completed if required validation has failed.

---

# Phase 1 - Project Foundation

## 1.1 Project Scaffolding

**Status:** `[ ]`

Create the initial project structure.

Requirements:

* Create the .NET solution.
* Create Clean Architecture projects:

  * JobTracker.Domain
  * JobTracker.Application
  * JobTracker.Infrastructure
  * JobTracker.Api
* Create test projects:

  * JobTracker.UnitTests
  * JobTracker.IntegrationTests
* Create the React frontend using:

  * React 19
  * TypeScript
  * Vite
  * Tailwind CSS
  * shadcn/ui
* Create the Playwright test project or configuration.
* Configure project references.
* Ensure the initial backend builds.
* Ensure the initial frontend builds.

**Completion Notes:**

None.

---

## 1.2 Git and Repository Setup

**Status:** `[ ]`

Create the initial repository configuration.

Requirements:

* Configure `.gitignore`.
* Configure `.gitattributes`.
* Configure `.editorconfig`.
* Create `.github/pull_request_template.md`.
* Configure GitHub Actions workflow structure.
* Configure Conventional Commit validation.
* Configure Pull Request title validation.
* Add frontend:

  * Build check
  * ESLint check
  * Prettier check
* Add backend:

  * Build check
  * Code style check
  * Unit test execution
  * Integration test execution
* Add Playwright workflow.
* Ensure workflows are appropriate for pull requests and pushes.

**Completion Notes:**

None.

---

## 1.3 Application Configuration Foundation

**Status:** `[ ]`

Create the application configuration structure.

Requirements:

* Configure ASP.NET Core configuration.
* Add environment variable support.
* Create example configuration files.
* Ensure secrets are not committed.
* Configure frontend environment variable handling.
* Create local development configuration.
* Define configuration naming conventions.
* Use GitHub Variables for non-sensitive CI/CD configuration.
* Use GitHub Secrets for sensitive configuration.

Do not hard-code environment-specific values.

**Completion Notes:**

None.

---

# Phase 2 - AWS and Database Foundation

## 2.1 AWS Connection Configuration

**Status:** `[ ]`

Create the backend AWS configuration foundation.

Requirements:

* Create AWS configuration classes.
* Configure dependency injection.
* Support configuration through environment variables and application configuration.
* Do not hard-code:

  * AWS credentials
  * AWS account IDs
  * resource identifiers
  * environment-specific values
* Ensure AWS services can be configured independently.

This feature only creates the configuration and connection foundation.

Do not implement authentication or database features yet.

**Completion Notes:**

None.

---

## 2.2 PostgreSQL and Entity Framework Setup

**Status:** `[ ]`

Configure PostgreSQL and Entity Framework Core.

Requirements:

* Add PostgreSQL Entity Framework provider.
* Create the application DbContext.
* Configure database connection using configuration.
* Create initial migration infrastructure.
* Configure local PostgreSQL development.
* Ensure database configuration supports environment variables.
* Add a basic integration test proving database connectivity.

Do not create the complete domain model yet.

**Completion Notes:**

None.

---

## 2.3 AWS Cognito Authentication Foundation

**Status:** `[ ]`

Configure AWS Cognito authentication.

Requirements:

* Configure Cognito settings.
* Configure JWT authentication in the backend.
* Validate Cognito access tokens.
* Create authentication configuration classes.
* Ensure configuration is environment-specific.
* Add authentication integration tests where practical.
* Do not expose Cognito secrets to the frontend.

This feature establishes authentication infrastructure.

User-specific application behaviour will be implemented later.

**Completion Notes:**

None.

---

## 2.4 AWS Infrastructure Foundation

**Status:** `[ ]`

Create the Terraform infrastructure structure.

Requirements:

* Create Terraform project structure.
* Configure providers.
* Configure environment variables.
* Create variable definitions.
* Create outputs.
* Configure AWS region through variables.
* Add infrastructure for required services as they are implemented.
* Ensure `terraform fmt` and `terraform validate` pass.

Do not provision unnecessary AWS services.

**Completion Notes:**

None.

---

# Phase 3 - Core Job Application Domain

## 3.1 Job Application Domain Model

**Status:** `[ ]`

Create the core Job Application domain model.

Requirements:

A Job Application must support:

* Company
* Job Title
* Location
* Date Applied
* Source
* Source Link
* Current Status
* Salary Range
* Next Action
* Notes
* Job Description

Rules:

* Date Applied defaults to the current date when creating a new application.
* Source should use a strongly typed value such as an enum.
* Status should use a strongly typed value such as an enum.
* Domain validation should be appropriate but not overcomplicated.

Initial sources:

* Seek
* Indeed
* LinkedIn
* Other

Initial statuses:

* Applied
* Phone Screen
* Technical Test
* Interview
* Offer
* Rejected
* Withdrawn

Add unit tests for important domain rules.

**Completion Notes:**

None.

---

## 3.2 Job Application Status History

**Status:** `[ ]`

Implement application status history.

Requirements:

Every status change must record:

* Job Application ID
* Previous Status
* New Status
* Changed At date and time

Rules:

* History records must not be modified as part of normal status updates.
* Status history must be persisted with the job application.
* Updating the current status and recording history must succeed or fail together.
* Persist timestamps consistently.

Add:

* Unit tests.
* Integration tests.

**Completion Notes:**

None.

---

## 3.3 Job Application Database Persistence

**Status:** `[ ]`

Persist Job Applications and Status History.

Requirements:

* Add Entity Framework configurations.
* Add database migrations.
* Configure relationships.
* Add appropriate database constraints.
* Add useful indexes where required.
* Add integration tests.

**Completion Notes:**

None.

---

# Phase 4 - Job Application API

## 4.1 Create Job Application API

**Status:** `[ ]`

Implement the API endpoint for creating a job application.

Requirements:

* Validate input.
* Default Date Applied to the current date when appropriate.
* Return an appropriate HTTP response.
* Persist the application.
* Add unit tests.
* Add integration tests.

**Completion Notes:**

None.

---

## 4.2 Get Job Applications API

**Status:** `[ ]`

Implement APIs for retrieving job applications.

Requirements:

* Get all job applications.
* Get a single job application.
* Return appropriate response models.
* Use efficient database queries.
* Add integration tests.

**Completion Notes:**

None.

---

## 4.3 Update Job Application API

**Status:** `[ ]`

Implement job application updates.

Requirements:

* Update editable fields.
* Validate input.
* Do not accidentally overwrite status history.
* Add unit and integration tests.

**Completion Notes:**

None.

---

## 4.4 Change Job Application Status API

**Status:** `[ ]`

Implement the dedicated status change workflow.

Requirements:

* Change the current status.
* Create a status history record.
* Record the date and time.
* Preserve previous history.
* Perform the operation consistently.
* Add unit tests.
* Add integration tests.

**Completion Notes:**

None.

---

## 4.5 Job Application Status History API

**Status:** `[ ]`

Implement retrieval of application status history.

Requirements:

* Retrieve history for a job application.
* Return history in chronological order.
* Include previous status.
* Include new status.
* Include change timestamp.

Add integration tests.

**Completion Notes:**

None.

---

# Phase 5 - Frontend Foundation

## 5.1 Frontend Application Structure

**Status:** `[ ]`

Set up the frontend application structure.

Requirements:

* Configure routing.
* Configure API client.
* Configure application layout.
* Configure shadcn/ui.
* Configure error handling.
* Configure loading states.
* Configure environment variables.

Do not build all screens yet.

**Completion Notes:**

None.

---

## 5.2 Job Application Table

**Status:** `[ ]`

Implement the main Job Application table.

Display:

* Company
* Job Title
* Location
* Date Applied
* Source
* Status
* Salary Range
* Next Action

Requirements:

* Load applications from the API.
* Display loading state.
* Display error state.
* Support empty state.

Add relevant frontend tests.

**Completion Notes:**

None.

---

## 5.3 Add Job Application

**Status:** `[ ]`

Allow users to add a new job application.

Requirements:

* Provide an add application action.
* Provide inputs for all required fields.
* Default Date Applied to the current date.
* Validate user input.
* Save through the backend API.
* Refresh the application table.

Add Playwright coverage.

**Completion Notes:**

None.

---

## 5.4 Edit Job Application

**Status:** `[ ]`

Allow users to edit an existing application.

Requirements:

* Edit application fields.
* Persist changes through the API.
* Display validation errors.
* Refresh the updated data.

Add Playwright coverage.

**Completion Notes:**

None.

---

## 5.5 Change Job Application Status

**Status:** `[ ]`

Allow users to change application status.

Requirements:

* Provide status selection.
* Call the dedicated status change API.
* Update the displayed status.
* Ensure the backend creates the status history record.

Add Playwright coverage.

**Completion Notes:**

None.

---

## 5.6 Job Application Details

**Status:** `[ ]`

Implement a detailed view or expandable section for a job application.

Include:

* Source Link
* Notes
* Full Job Description
* Status History

Do not overload the main table with long text fields.

Add relevant tests.

**Completion Notes:**

None.

---

# Phase 6 - Authentication User Experience

## 6.1 Frontend Authentication

**Status:** `[ ]`

Implement the frontend authentication flow using AWS Cognito.

Requirements:

* Sign in.
* Sign out.
* Protected application routes.
* Token handling.
* Authentication error handling.

Do not expose secrets in the frontend.

Add Playwright coverage where practical.

**Completion Notes:**

None.

---

## 6.2 User Data Isolation

**Status:** `[ ]`

Ensure users can access only their own job applications and related data.

Requirements:

* Associate job applications with authenticated users.
* Extract the user identity from the validated backend token.
* Enforce ownership checks in the backend.
* Prevent users from accessing another user's application data.

Add integration tests for authorization.

**Completion Notes:**

None.

---

# Phase 7 - Reporting

## 7.1 Job Application Summary

**Status:** `[ ]`

Implement summary reporting.

Include:

* Total applications.
* Applications by status.
* Applications by source.
* Applications over time.

Use status history where appropriate.

Add backend and frontend tests.

**Completion Notes:**

None.

---

## 7.2 Status Timeline Reporting

**Status:** `[ ]`

Implement reporting based on status history.

Potential metrics:

* Number of applications reaching interview.
* Number of technical tests.
* Number of rejections.
* Average time between statuses where meaningful.

Keep reporting simple for the first version.

**Completion Notes:**

None.

---

# Phase 8 - CV Management

## 8.1 CV Upload

**Status:** `[ ]`

Implement CV upload.

Requirements:

* Upload supported CV formats.
* Validate file type.
* Validate file size.
* Associate the CV with the authenticated user.
* Store file metadata.
* Do not expose files publicly.

Do not implement CV scoring yet.

Add relevant tests.

**Completion Notes:**

None.

---

## 8.2 CV Storage

**Status:** `[ ]`

Implement persistent CV storage.

Requirements:

* Choose the appropriate storage approach.
* Configure storage through environment configuration.
* Ensure uploaded CVs are private.
* Store metadata in PostgreSQL where appropriate.
* Do not hard-code storage configuration.

Add integration tests where practical.

**Completion Notes:**

None.

---

# Phase 9 - AI CV Scoring

## 9.1 Gemini Integration Foundation

**Status:** `[ ]`

Create the Gemini integration.

Requirements:

* Create a simple application interface for CV scoring.
* Create the Gemini implementation.
* Load Gemini configuration from application configuration.
* Load API keys from secrets or environment variables.
* Do not expose the API key to the frontend.
* Support test doubles or mocks for automated tests.

Do not tightly couple the application domain to Gemini.

**Completion Notes:**

None.

---

## 9.2 CV Text Extraction

**Status:** `[ ]`

Implement extraction of text from supported CV files.

Requirements:

* Extract text from supported file formats.
* Handle invalid files gracefully.
* Avoid sending unnecessary file content to the AI service.
* Add tests where practical.

**Completion Notes:**

None.

---

## 9.3 CV Scoring Against Job Description

**Status:** `[ ]`

Implement CV scoring.

Requirements:

* Select a CV.
* Select or provide a Job Application.
* Use the Job Description.
* Send relevant CV and job description content to Gemini.
* Request a structured response.

The result should include:

* Overall score.
* Strengths.
* Missing or weak areas.
* Suggested improvements.

The backend must validate and handle invalid AI responses.

Add tests using a controlled AI service implementation.

**Completion Notes:**

None.

---

## 9.4 CV Score User Interface

**Status:** `[ ]`

Implement the CV scoring user interface.

Requirements:

* Select a CV.
* Select a Job Application.
* Start scoring.
* Display score.
* Display strengths.
* Display gaps.
* Display suggested improvements.
* Display loading and error states.

Add Playwright tests.

**Completion Notes:**

None.

---

# Phase 10 - Application Quality and Release Preparation

## 10.1 Error Handling and Logging

**Status:** `[ ]`

Implement consistent application error handling and logging.

Requirements:

* Backend exception handling.
* Structured logging where appropriate.
* Do not log secrets or sensitive information.
* User-friendly frontend error messages.

**Completion Notes:**

None.

---

## 10.2 Final Test Review

**Status:** `[ ]`

Review the entire application test suite.

Requirements:

* Review important backend business logic.
* Review integration test coverage.
* Review Playwright user workflows.
* Remove redundant tests.
* Add missing meaningful tests.
* Ensure tests are reliable.

**Completion Notes:**

None.

---

## 10.3 Documentation Review

**Status:** `[ ]`

Review project documentation.

Requirements:

* Ensure GitHub Wiki documents implemented features.
* Ensure architecture documentation matches the actual application.
* Ensure setup instructions are correct.
* Ensure AWS configuration is documented without secrets.
* Ensure CI/CD documentation is current.
* Ensure README contains accurate quick-start instructions.

**Completion Notes:**

None.

---

## Current Next Feature

**Next Feature:** `1.1 Project Scaffolding`

Do not change this manually unless the feature order changes.

When a feature is completed:

1. Mark it `[x]`.
2. Add concise completion notes.
3. Set `Current Next Feature` to the next incomplete feature.
