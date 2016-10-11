Users
=====

## Templates

When an user with templates does a login, the tags of each template are merged one by one onto its own tags.

The templates are merged sequentially (in the order they were added). If some template has templates, the sub-templates tags are merged before the parent template.

When merging tags, if some tag doesn't already exists in a prefix for an user, it is added; if it already exists, it is ignored.

## Sessions

Whenever a user logs in into Nexus, a session ID is created an assigned to her. From that point on, every single interaction performed in Nexus will be attached to that session. 

This allows Nexus admins to track down every user action and also control current logged in users: imagine you deploy a service which behaves in a not very polite way (probably due to a programming error, no doubt on that) and it's flooding the systems with messages; you as Nexus admin can change its credentials and kick current session out of the system so it won't be able to log in into Nexus and stop current flooding (BTW, don't forget to contact its maintainer and tell him to fix the issue).

Tags
====

System and user space

Permissions
===========

admin, push, pull, ...