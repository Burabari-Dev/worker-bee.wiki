# Design
Matters arising during the design of the software would be documented here. This should help to clarify why certain approaches were taken when I revisit this software in the future.

### Design Decisions
- Big User table with Staff and RemoteWorker views
  - REASON: Staff and RemoteWorker are children of User
  - Data would be created and updated on the User table
  - Data would be read from the child Staff and RemoteWorker views


### Class Diagram
---
![Class Diagrams](https://user-images.githubusercontent.com/78781848/161081422-ed5c63ca-cc62-4626-9e97-82a848f3d0ad.png)



### Entity Relationship Diagram 
Todo

 