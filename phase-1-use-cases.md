## Introduction
The following are the use cases being planned for phase 1. These are driven from the [[phase 1 requirements]].  

##Project Entity
Project - States:  
1.	New
2.	In Process (One or more Sub Project are not in “Complete” state)
3.	Ready for Production
4.	Complete


State changes are linear. All states are automatic except one. “Ready for Production” to “Complete” is manual. There can be multiple iterations between “In Process” and “Ready for Production” states.  

Sub Project - States:  
1.	New
2. Book scan complete
2.	OCR Complete
3.	Assigned
4.	Proof Read Complete 
5.	Proof Read Rejected
6.	Audit Complete

State changes are linear. Most of the states changes are manual. There will be multiple iterations between “Assigned”, “Proof Read Complete” and “Proof Read Rejected” states. When all sub projects will be marked as “Audit Complete”, parent project will be moved to “Ready for Production” state.  

### Functional Use Cases
Actors (Roles):  
1.	Admin
2.	Project Admin
3.	Volunteer
#### Use Cases - Common
*	Login
*	Logout
#### Use Cases – Admin 
*	Create User
*	Deactivate User
*	Activate User
*	Assign Role
*	All use cases for other roles (Project Admin, Volunteer)


#### Use Cases – Project Admin
*	Create Project (Metadata)
* upload scanned book
*	View Project
*	Edit Project 
*	Deactivate Project
*	Activate Project 
*	Search Project (Filters - Name, Date Created, State)
*	Create Sub Project (Split book, from already uploaded files)
*	View Sub Project for Project
*	Edit Sub Project
*	Delete Sub Project 
*	Assign Volunteer to Sub Project in “New” State (for proof read)
*	Assign Volunteer to Sub Project in “Proof Read Rejected” State (for proof read)
*	View documents of projects
*	View document of sub project
*	View all document versions of sub project (various states) 
*	Mark project from “Ready for Production” to “Complete”
*	All “Volunteer” use cases 

#### Use Cases – Volunteer
*	View assigned active projects (Project Name, Status, Date Assigned)
*	View project history (Completed Projects)
*	View “Assigned” sub projects – “New” and “Proof Read Rejected”
*	Upload proof read document 
*	Mark assigned sub project as “Audit Complete”
*	View all “Proof Read” sub projects
*	View all “Proof Read Rejected” sub projects
*	Mark assigned sub project as “Proof Read” 
*	Mark assigned sub project as “Proof Read Rejected” with comments
#### Tech Use Cases
*	All state changes at project level
*	Initiate OCR
* Break up project into sub-parts
* assign volunteers to sub-projects from the list of volunteers assigned to the project, if available.
*	Stitch different sub project to single word file.

## Reports
1.	Dashboard (With Drill down to listing and search capability)
a.	Project count 
b.	Project - Completed count
c.	Project  - In Process count
d.	Project  - Ready for production
e.	Sub Project count – New
f.	Sub Project count – Assigned
g.	Sub Project count - Proof Read
h.	Sub Project count - Proof Read Rejected
i.	Sub Project count – Audit Complete
j.	Active user count
2.	All active users with ability to search
a.	Drill down - View assigned sub projects
b.	Drill down - View completed sub projects
3.	Most active Volunteers (month and year)
4.	Most inactive Volunteers (month and year)
5.	List of volunteer in term of highest turn around time
6.	List of volunteer in term of Lowest turn around time

