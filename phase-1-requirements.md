## Introduction
This is an evolving doc that we update as we discuss phase 1 more. 

### High level items
* There can be several user roles in the application
  * Project admin
  * volunteer
* Project admin can create a project and subprojects within a project.
* Volunteers can also create sub projects.
* A Book is a project and each chapter is a sub project.
* There is a workflow at project level and a subproject level.
* A project admin can add people to each step in each workflow at the time of creation of the project or later..



### workflow for a book:
1. Create the meta data for a book 
2. Start project: define the people at various steps
2. Wait for all sub projects to finish.
3. Upload the final book to sugam pustakalaya or other common library


### Workflow for chapter
step | input | output
1. Scan | physical book| PDF 
2. Initiate OCR | PDF | Word Doc
3. Proof read | OCR word doc | edited version of the word doc
4. QA1 | edited word doc | approve or reject decision along with word doc with track changes.
 5. QA2 | edited word doc | approve or reject decision along with word doc with track changes.
6. on rejection | | go to step 3
7. on approval | | workflow complete


### Reporting
To be flushed out after the POC.