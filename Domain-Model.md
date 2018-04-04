Please find review comments at [[domain-model-review-comments]]
## Entities
All master entities will have following common fields
* Created By
* Created Date
* Updated By
* Updated Date
* Version

## Authentication and Authorisation
### User
* Name
* Email (id)
* Mobile

### Role
* id
* Name

There are 5 roles identified

1. Super User (Can create reseller organisation (see below))
1. Reseller Admin (Can create/manage organisation)
1. Organisation Admin (Can create projects and sub projects)
1. Project Manager (Manage project and sub project)
1. Volunteer (Can proof read and compile)

_Volunteer can take up following tasks._ 
1. Proof Reader 1
1. Proof Reader 2
1. Compiler

_Same volunteer can be Proof Reader 1 for project A where as he can be Compiler for Project B but with in same organisation_

### Permission
* id
* role id
* url

### User Role
* user id
* role id

## Admin Entities

### Reseller (One reseller have multiple organisation)
* id
* name
* contact person name
* mobile
* email
* address
* active

### Reseller Usage Plan

* id
* quota period (in days)
* quota limit

### Reseller Usage Quota

* id
* reseller id
* quota start date
* quota end date
* quota limit
* current usage

_Any change in quota limit need to be captured as history_

### Organisation

* id
* reseller id
* name
* code (multi tenancy attribute)
* contact person name
* mobile
* email
* address
* active

### Organisation Usage Plan

* id
* org id
* quota period (in days)
* quota limit

### Organisation Usage Quota

* id
* org id
* quota start date
* quota end date
* quota limit
* current usage

_Any change in quota limit need to be captured as history_

## Project Entities

### Project
* id
* org id
* Project Name

### Project Files
* id
* project id
* file url

### Sub Project
* id
* project id
* Optional Name
* status

### Sub Project Files Unprocessed (Pdf and Image Documents)
* id
* org id
* sub project id
* file url

### Sub Project Files Processed (Word Document)
* id
* org id
* sub project id
* sub project file id
* file url

### Volunteer (One to One entity with User)
* user id
* org id
* is paid
* pages processed as proof reader 1
* pages processed as proof reader 2
* pages processed as compiler

### Volunteer Sub Project
* user id
* org id
* project id (not normalised table design but thats fine)
* sub project id