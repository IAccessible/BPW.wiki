## introduction
This page defines the POC for phase 1.


### platform discussion
Below is the log of discussions and research done so far:
* Traditional CMS like Drupal, alfresco, nuxeo, or share point seemed like the first choice. However, this project doesn't really have rich content publishing to Web kind of requirements. What we really need for this project is a workflow engine with some human interaction at each step in the workflow and some reports about the various workflows in progress and completed. Workflow is provided by traditional CMS software but they also have a lot of other things that we don't need here.
* We looked at several workflow tools like alfresco process services, activiti, jbpm, camunda, and bonita. These are all well suited for what we need to do and have their individual pros and cons.
* All cloud vendors, however, provide the same or similar workflow capabilities as teh tools above -- aws step functions, azure flow functions, and google cloud functions. These are almost free to use, are well documented, and provide everything we need for our project.
* All cloud vendors also provide OCR capabilities for image recognition. Currently, google cloud vision API provides recognition for the largest number of Indian languages. This basically makes google as the de-facto choice for the cloud vendor for this project.

### POC requirements
This is a subset of the workflow being defined on the [[phase 1 requirements]] page. We will create the following:
* 1 screen to allow a user to create a book project and enter book name and author.
* Allow the user to upload 2 pages of scanned content
* Call the google cloud vision api to OCR the content.
* When the OCR is complete, workflow should automatically move to the proof reading step. For this POC, the same user does proof reading also.
* the user should be able to download the content to be proof read, make edits and upload the final doc to mark the proof reading step as complete.