# Entities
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
There are 4 roles identified
1. Super User (Can create/manage organisation)
1. Organisation Admin (Can create projects and sub projects)
1. Project Manager (Manage project and sub project)
1. Volunteer (Can proof read and compile)

_Volunteer can take up following tasks._ 
1. Proof Reader 1
1. Proof Reader 2
1. Compiler

_Same volunteer can be Proof Reader 1 for project A where as he can be Compiler for Project B_

### Permission
* id
* role id
* url

### User Role
* user id
* role id

## Admin Entities

### Organization
* id
* name
* code (multi tenancy attribute)
* contact person name
* mobile
* email
* address
* active

### Usage Plan
* quota period (in days)
* quota limit

### Usage Quota
* org id
* quota start date
* quota end date
* quota limit
* current usage

## Project Entites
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
* id
* user id
* org id
* is paid
* pages processed as proof reader 1
* pages processed as proof reader 2
* pages processed as compiler