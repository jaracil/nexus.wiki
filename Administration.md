Users
=====

## Templates

When an user with templates does a login, the tags of each template are merged one by one onto its own tags.

The templates are merged sequentially (in the order they were added). If some template has templates, the sub-templates tags are merged before the parent template.

When merging tags, if some tag doesn't already exists in a prefix for an user, it is added; if it already exists, it is ignored.

## Sessions

Tags
====

System and user space

Permissions
===========

admin, push, pull, ...