# Employee Onboarding (ServiceNow)

A scoped ServiceNow application that automates new-hire onboarding. A manager submits one catalog request, which triggers manager approval and creates tasks for IT, HR and Facilities.

## Features
- Catalog item "New Employee Onboarding" with 10 variables
- UI policy: Laptop type appears only when a laptop is needed
- Catalog client script: start date cannot be in the past
- Flow Designer flow: manager approval, then three catalog tasks
- Custom roles: Admin, User, Onboarding Fulfiller, Onboarding Approver

## How it works
1. A requester fills in the form (name, department, start date, manager, laptop and access needs).
2. The flow sends an approval to the reporting manager.
3. Once approved, it creates three catalog tasks assigned to Onboarding IT, Onboarding HR and Onboarding Facilities.

## Screenshots
### Request form
![Catalog form](screenshots/Catalog_form.png)

### Fulfillment flow
![Flow overview](screenshots/Flow_overview.png)

### Manager approval
![Approval record](screenshots/approval_record.png)

### Generated tasks
![Catalog tasks](screenshots/Catalog_tasks.png)

## Requirements
- ServiceNow Personal Developer Instance (Brazil)
- Application scope: `x_2254716_employ_0`

## Setup
1. In ServiceNow Studio, choose Import from Source Control and enter this repo's URL (main branch).
2. Create three groups manually: Onboarding IT, Onboarding HR, Onboarding Facilities.
3. Activate the flow "Employee Onboarding Fulfillment" and set it on the catalog item (Process Engine tab).

## What I learned
- **Scoped applications:** I built everything inside a scoped app so the work stays isolated and can be committed to Git. Records created in the wrong scope (Global) are left out of the repo, so I learned to check the application picker before creating anything.
- **Source control with GitHub:** I linked the app to a repository using a personal access token and a Basic Auth credential, then committed in small steps with clear messages. I also learned to pull from the repository before committing after editing files on GitHub.
- **Service Catalog design:** I created a catalog item with ten variables, unique variable names, and sensible ordering. Names must be unique per item, and the Name field (for example `employee_name`) is what scripts and flows depend on.
-**UI policies and client scripts:** A UI policy shows Laptop type only when a laptop is needed, and a catalog client script blocks start dates in the past using `g_form` and `getDateFromFormat`.
- **Flow Designer:** I built a flow with a Service Catalog trigger, Get Catalog Variables, Ask For Approval, an If condition, and three Create Catalog Task actions. I learned why the Wait option should be off when tasks must be created in parallel.
- **Troubleshooting:** I fixed duplicate variable names, replaced a default execution plan with a flow on the item, tested as different users, and corrected a spacing bug in task descriptions by placing test orders and checking the results.
