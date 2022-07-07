# Welcome to the Taskin wiki!

## Target Audience:
SMB - Startups that need task management software with field options restrictions and SSO (LDAP > Active Directory)

## Technical Aspects:
Multi-Tenant
- In configurations > SoloTenancyEnabled = true ∴ runs by default for simple businesses.


- Completely Free without restrictions when self-hosted
  - Pay for support + consultation fee
  - Pay for hosting
  - Everything is unlimited always
  - No feature requests
  - Accept optional "Pay What It's Worth" into Paypal or other payment gateway/s.


## Authentication of Users primarily using [SSO via LDAP](https://www.openldap.org/)
- Mixed with standard authenticated users from the local database
- Generate JWT


## Tech Stack:
- .NET 7 C# 11
- Blazor + MudBlazor
- SQLite (File-Based Storage DB)
  - https://www.sqlite.org/whentouse.html
  - Tools: SQLite and SQL Server Compact Toolbox ([by ErikEJ](https://marketplace.visualstudio.com/items?itemName=ErikEJ.SQLServerCompactSQLiteToolbox))
- Entity Framework Core (ORM)
- Swagger
- CoreWCF
  - This will also provide the contract-first approach to the API
  - Investigation and POC required (i.e does it work in combination with JWT, HTTP authentication?)


## It's not a micro-service - do we still use gRPC?
- Advantages for us are the implementation of Contracts that gRPC brings.
- We already know gRPC
- Alternative from gRPC, CoreWCF?


## Depends on infrastructure?
- Monolithic Service
- N-Tier Layered // Separated Assembly/DLL Projects // But no micro-services, we need to keep the infrastructure simple and easy to run.
  - UI (Blazor)
  - API
  - Database w/Models (ORM)
  - Logic (ORM Operations)

Communications: API <--> UI
- Restful (Swagger)
- We would like to retain a contract-first API
  - Can it be done using CoreWCF?
  - https://corewcf.github.io/blog/2022/04/13/webhttp

The Running Infrastructure
- docker-compose up -d

> And that's it... Super easy for anyone to run with Docker installed

> _-f docker-compose.yml -f docker-compose.override.yml_

> They could generate/purchase their SSL certificates and change settings in the docker-compose.override.yml, but this is still super easy

## Solution + CSProjects
Only one solution
- Server
  - Logic
  - Database
  - Mapping
  - Validation (Backend)
  - Models
  - API (includes Startup / thin just forwards the restful api calls to the logic layer)
- Client
  - Pages
  - Dialogs
  - Mapping
  - Validation (UI)
  - Resource File (Only in English) Q? Do we use multiple resource files?
  - Web (Startup)
- Testing
  - Server
  - Client


# Design Ideas
- Possible Features that we want
- Understand the strucutre of Agile/Scrum (roadmap -> themes -> epics/user stories -> tasks [bug, issue, enhancement, idea, single depth subtask relations, but with multi-linked tasks relations])
- Custom Fields that can be made required or optional (for example Estimations)
- Simple time tracking field(s) - ability to add multi-time tracking entries per user

- Be able to organise epics, user stories and tasks into boards.
  - Kanban View
  - Table/Listing View

- Free Text Fields
  - Markdown or JSON (using EditorJS)


- Update the email address and password of the currently logged-in user
- Some basic user administration for the local database users
- Basic email notifications (via SMTP only - use SparkPost for free)

- Account creation process - creates their own tenancy in the system - first-time registration for that email address, ask for tenancy details such as the business name
  - In the database, this will create a tenancy id used for managing resources in that tenancy.
  - Only an administrative and standard user role (role(s) value is stored in the JWT)
  - ??? Can not create any more accounts/users (unless via SSO) until SMTP settings are entered ???
  - Magic Links only // we need SMTP


### What is not included
- Files (no uploads of any kind to be supported)
- No complex roles or grouping supported for permissions
- No sprint tracking
We will leave out sprint design and release dates... But we still want to measure time.
Create Sprint 01 (start date, completed date)
- Include/link a task from a user-story
Release Date -> Sprints -> Tasks (Measure Time)


## Next steps...
- Let's ask if we know any other csharp developers who want to get involved.
- Can we find a product manager, happy to offer some help and guidance in getting this project more organised.
  - Need to break up the [initial task planner](https://github.com/users/kibblewhite/projects/2/views/1) into actual tasks and delegate those tasks between us (Note the link provided here is accessible to project members only)

