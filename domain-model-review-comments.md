Manish's review comments:  
* roles:
** don't understand the difference between organization admin and project admin.
** in my opinion, organization admin and reseller admin should be merged. All organizations can be resellers. We don't need an explicit reseller role.
** volunteer is not a role. Volunteer is not anything at all in the system.
** proof reader 1, proof reader 2 and compiler are all roles by themselves.

* One user can have one or more roles from the list of all roles. None of the roles are cumulative. This removes the need for one user to be limited to one organization. * The same user can have different roles in different organizations.

* Instead of the UserRole entity, create UserPermission to limit it to the organization.
* User and role will never be directly related -- only via permission.
* Reseller and Organization entities should be merged.  All organizations are first class citizens of the system. The reselling of quota should simply reduce the seller's quota and increase the beneficiary organization's quota. We'll need to keep a trail of this transaction somehow but other than that, this is much simpler.


Add a parent organization 
