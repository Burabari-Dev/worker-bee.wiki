## Remote Workers Management Solution (_Alias **WorkerBee**_)
WorkerBee is a web application that aims to provide a solution for management of remote workers.

### JUSTIFICATION
Post COVID-19 pandemic, remote work has become a popular option for company hires. This in turn creates the need for an efficient way of managing these remote workers.

### SOLUTION
This solution is primarily targeted at a Software Company, it can be extended to fit other types of companies, it is a work in progress. The use cases would keep evolving over time to handle new scenarios as the case arises. Hopefully, the new features would be captured here under the **Feature Update ([_date_])** sections.

### FEATURE UPDATE (none)

### INITIAL FEATURES
LEGEND
---
- Company -> Entity hosting and running the WorkerBee application
- Client -> Entity giving Company work to complete

#### Summary of Managed Activities
* Company **Admin** sets up the application, setting the name and logo of the company, assigning **Privileges** to **Roles**, creating **User Accounts** for company **Staff**, assigning roles to staff and specifying list of skills required of **Remote Workers**.
* Remote Worker signs on and logs into the application. Remote worker in "initiation state" (_cannot do work_).
* Remote worker set's up **personal profile**.
* Company staff (Lawyer) uploads work contract document to remote worker profile.
* Remote worker signs contract document, Remote Worker in "active state" (_can do work_).
* Company staff (Technical Mgr) creates a **client project** anytime a **client** contracts company to perform some work.
* Company staff (Technical Mgr) divides the project into logical **jobs**.
* Company staff (Project Mgr) assigns jobs to remote workers based on skills and current workloads.
* Remote worker completes the job and notifies company.
* Company staff (Accountant, Project Mgr, Technical Mgr) is alerted of job completion
* Technical Mgr confirms that job is complete.
* Company staff (Accountant) pays Remote Worker using integrated 3rd party payment providers.

The following image illustrates these features:
![Remote Workers Overview](https://user-images.githubusercontent.com/78781848/159703266-53c7804b-0f67-4ffd-9d30-f62887c699c7.png)

* Access to app features and actions would be granted through permissions.
* Related permissions would be grouped together in roles.
* Every user would need to be authenticated before using the system.

#### Summary of Model/Entities
* User/Staff
* User/Remote-Worker
* Project
* Job
* Client
* Work-Completion-Notice
* Payment
* Contract
* Role
* Permission
