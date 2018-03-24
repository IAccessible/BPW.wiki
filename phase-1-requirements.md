## Introduction
This is an evolving doc that we update as we discuss phase 1 more. The [[phase-1-use-cases]] page details some of the below requirements and there is significant overlap here.

### High level items
* There can be several user roles in the application
  * Project admin
  * volunteer
* Project admin can create a project and subprojects within a project.
* Volunteers can also create sub projects.
* A Book is a project 
* The unit of work given to one volunteer at a time for proof reading or QA is a sub project. 
* There is a workflow at project level and a subproject level.
* A project admin can add people to each step in each workflow at the time of creation of the project or later.



### workflow for a Project:
1. Create the meta data for a book 
2. Scan the physical book and upload the pdf or image files.
3. Initiate the OCR and split the book into sub-projects to be handed off to proof readers.
2. Start project: define the people at various steps
2. As sub-projects finish, do a 10% audit on the quality and if the quality is bad, restart the sub-project workflow.
3. Add headings and other structure to the book required for daisy book production.
3. Upload the final book to sugam pustakalaya or other common library


### Workflow for sub-project:
step | input | output
3. Proof read | OCR word doc | edited version of the word doc
4. QA1 fixes errors not picked up by proof reader | edited word doc | refined edited doctrack changes.


### API specs
1. The API specs for the create book workflow are in [book-api](files/Book-API.xlsx "book-api") .

### Reporting
To be flushed out after the POC.