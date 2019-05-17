Goals:
BSafes' goal is to provide end-to-end encrypted note-taking and office filing for teams and individuals.

Requirements:
* Every bit of member data is encrypted on device before being sent to server;

***
* The first member who signs up for BSafes service becomes the master member.
* The master member could add as many managed members as needed.
* Every member keeps her own encryption key, a member key.
* Every member has a personal workspace.
* All items in a personal workspace can only be accessed by the owner.
* A member can create, edit, delete as many items as she needs.
* A member could rearrange the positions of items.
***
* A member can have items of several types, including
  * Page - the basis of all other item types.
  * Folder - A folder could only contain other pages, page order could be rearranged.
  * Notebook - A notebook is a collection of pages ordered by page number.
  * Diary - A diary is a collection of pages ordered by date.
  * Box - A box can contain any types of items.
* Every item has its own revision history. Whenever an item is updated, a new version is created.
* A page has following areas
  * Tags
  * Title
  * Content
  * Gallery
  * Attachments
  * Comments

***
* A member can create as many teams as needed.
* Every team has a team workspace.
* A team workspace has its own team key.
* A team member can add other members to the team.
* A team member can create, edit, delete as many items as she needs.