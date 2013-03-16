# Introduction
Azkaban2 is a ground-up re-design of the old azkaban. One of the design goals is to make Azkaban secure, especially on secured Hadoop installation in enterprise environment.

To achieve this goal, we have introduced a number of security features/concepts into Azkaban2:



## Login:
Azkaban2 requires login. Either use the default xmlUserManager or implement your own LDAP user manager. This way we have authentication into Azkaban2.

## Session:
User access into Azkaban2 is sessionized. Your browser also cache session cookie that expires in 24 hrs. This way, we have audit information of which user is performing what operations. Whenever the cookie expires, or the IP is changed, Azkaban2 will redirect you to the login page.

## User permissions :
With authentication of sessions and logins, we can enforce a set of authorization rules. Currently these permissions are per project based or role based.

Current permission include ADMIN, READ, WRITE, EXECUTE, SCHEDULE.

READ permission
gives the user permission to access logs.

WRITE permission
gives the user permission to upload new project files and edit jobs.

EXECUTE permission
gives the user to execute the flows in the project.

SCHEDULE permission
gives the user to schedule the flows and set SLAs.

ADMIN permission
gives the user all access to the project.

### Granting permissions:
For most users, when one (user A) creates a project (project P) in Azkaban2, one is the ADMIN of her own project. ADMIN permission has all permissions to this project.

A can upload new project files to P, can view logs of P, etc. 

A can also grant permissions to other valid users. Let's say A wants to grant READ and EXECUTE permissions to B. A can go to projects page, 

(need to figure out how to put screen shots here, or just clicked the named button)

and click the Permissions button on the top right to go to the permissions page: 

(need to figure out how to put screen shots here, or just clicked the named button)

From the permissions page, one (ADMIN) can grant another valid user the necessary permissions.

One can also grant permissions to certain user groups.

## Proxy Users:
From the permissions page, one (ADMIN) can also add proxy users to the project. This needs to be distinguished from the EXECUTE permission a user might have.

While login into Azkaban2, the user authenticates that he has an Azkaban2 account, that doesn't equal to he has an account on production cluster. Furthermore, he may want to run a work flow as a headless user, which Azkaban2 does not authenticate upon login. This production cluster account is called "proxy user" in Azkaban2, and needs to be explicit added to each project.

While an ADMIN can give another user EXECUTE permission, one may not be allowed to run the flow "as" anybody. For example, in the above case, user A creates the project P, and grants EXECUTE permission to user B. This doesn't mean the flows in project P can run as user B. B can invoke the run, but the flow still runs either as user A or a headless user A has access to, say H. In this case, after creating the project and before running any flows, A needs to add A and H both as proxy user in the permissions page.

By doing this, we make sure only restricted users can run as certain headless users in Hadoop.
