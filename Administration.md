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

Tags are key-value data pairs related to a user in an specific path. Let's say that user *bob* has the profile *advanced* whenever he is interacting with *systemA* and profile *devops* whenever he does interact with *systemB*. In this case his tags in these paths would be:

```
Prefix: [path.to.systemA]
   profile: advanced

Prefix: [path.to.systemB]
   profile: devops
```

So a task push triggered by this user to path.to.systemA.check will inherit *profile: advanced* whereas a push to path.to.systemB.deploy will inherit *profile: devops*. Take into account that Nexus does not understand what the *profile* tag means, it's just business user metadata.

This being said, there are a few special tags that are understood and affect how Nexus works. In order to differentiate them from the business-space tags, we have the convention of naming them with an starting @. For example we have:

* @task.push
* @task.pull
* @admin
* @template

Permissions
===========

Authorization in Nexus is handled with special (by convention) tags, all of them name with an starting @. Currently we have:

* @task.push: the user with this tag set to true / 1 is allowed to push task requests to the path associated with this tag

* @task.push: the user with this tag set to true / 1 is allowed to pull task requests to the path associated with this tag

* @admin: 

Other special tags
==================

@template: user with this tags inherits all tags defined in the associated user path. If the value is a list of paths, they are evaluated from left to right, overwriting in case of conflict with the most recent value.