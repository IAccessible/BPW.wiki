## Manish's review comments:  
1. roles: 
 - don't understand the difference between organization admin and project admin. 
 -  in my opinion, organization admin and reseller admin should be merged. All organizations can be resellers. We don't need an explicit reseller role. 
 - volunteer is not a role. Volunteer is not anything at all in the system. 
 - proof reader 1, proof reader 2 and compiler are all roles by themselves. 
 - One user can have one or more roles from the list of all roles. None of the roles are cumulative. This removes the need for one user to be limited to one organization.
 - The same user can have different roles in different organizations.
2. In the Role entity, also store the orgId as a foreign key. A new set of these entries will be created every time a new organization is created. This will give us the flexibility of having different roles for different organizations, if we need it in the future.
3. The same thing will happen for permissions. a new set of permission rows will be created when a new organization is created.
3. Reseller and Organization entities should be merged.  All organizations are first class citizens of the system. The reselling of quota should simply reduce the seller's quota and increase the beneficiary organization's quota. We'll need to keep a trail of this transaction somehow but other than that, this is much simpler.
4. The contact person details in the organization should be just a userId foreign key. Move all the person attributes to the user entity
5. I don't understand the multitenancy attribute "code".
6. The organizationUsagePlan and OrganizationUsageQuota entities are not obvious. Shouldn't one have a foreign key into the other. I don't understand how these will be used.
7. There should be a file entity. This should be a foreign key into the ProjectFile, SubProjectFileUnprocessed, and SubProjectFileProcessed entities.
8. Project should have a compiler field of type userId (foreign key).
9. SubProject should have ProofReader1 and ProofReader2 of type userId (foreign key).
10. SubProjectUnprocessed should have NumberOfImages (int).
11. SubProjectProcessed should have NumberOfPages or NumberOfWords or both. I think proof readers are paid by Word count or page count (to be closed with Dipendra).
11. Project should have Status (enum from some lookup table).
12. ProjectFile should have sequence (int)  - if user uploads multiple files for one project as we discussed.
13. SubProject should have Sequence (int).
14. We need some way to track the workflow. Just the status field will not be sufficient on the sub project. This history is required for not just running the workflow but also for determining payments, ensuring SLAs for the proof readers and generating reports of things like how many items done by a particular proof reader were rejected. Need more thought on this.
15. Volunteer is not an entity in the system. The paid status should be tracked per project for each user assigned to that project. In that sense, we need :  
#### ProjectUser
 - ProjectId (foreignKey)
 - UserId (foreign key)
 - IsPaid
 - We need to talk this through with Dipendra to come up with a simple model that can be adopted for the multiple different organizations that will use the system and is not over complicated for us to implement.




