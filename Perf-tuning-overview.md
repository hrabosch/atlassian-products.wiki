# Few hints
**Watch a swapping! With low RAM, server start swapping heap data to harddrive-> more IOps -> slower.**

**Database settings and database conection pool size**

## Caches (For Confluence)
Check the 'effectiveness' versus the 'percent used'. A cache with a low percent used need not have its size lowered; it does not use more memory until the cache is filled.

Cache configurations are stored in `<confluence-home>/shared-home/config/cache-settings-overrides.properties `
For Confluence Data Center (clustered) it can be found in  `<confluence-shared-home>/config/cache-settings-overrides.properties` (in the shared home directory for the cluster).

**Content Objects cache (com.atlassian.confluence.core.ContentEntityObject)** should be set to at least 20-30% of the number of content entity objects (pages, comments, emails, news items) in your system. To find the number of content entity objects, use the query `select count(*) from CONTENT where prevver is null`.

**Content Body Mappings cache (com.atlassian.confluence.core.ContentEntityObject.bodyContents)**
should be set to at least 20% of the number of content entity objects (pages, comments, emails, news items) in your system. To find the number of content entity objects, use the query `select count(*) from CONTENT where prevver is null`.

**Embedded Crowd Internal User cache (com.atlassian.crowd.model.user.InternalUser)**
should be set to the number of users you have in the internal directory.  You can discover this number by using the following SQL: `SELECT COUNT(*) FROM cwd_user u JOIN cwd_directory d ON u.directory_id = d.id AND d.directory_name = 'Confluence Internal Directory';`

**Embedded Crowd Users cachecom.atlassian.confluence.user.crowd.CachedCrowdUserDao.USER_CACHE **
should be set to the number of rows in the cwd_user table. 
`SELECT COUNT(*) FROM cwd_user u;`

**Space permissions by ID cache (com.atlassian.confluence.security.SpacePermission) **
should be set to the number of space permissions in your deployment (a good rule of thumb is 20 times the number of spaces). You can find the number of space permissions using the query `select count(*) from SPACEPERMISSIONS`.



***
[GC tuning guide](https://confluence.atlassian.com/enterprise/garbage-collection-gc-tuning-guide-461504616.html)
***
[Proxying Atlassian server applications with Apache HTTP Server](https://confluence.atlassian.com/kb/proxying-atlassian-server-applications-with-apache-http-server-806032611.html)
***
## Jira Performance tips
**Index optimisation** is really important. If you receive error like _Lock Timeout Waited 30000 miliseconds_, it is good point to start reindexing.

**Permission checks are expensive** and if you havent allow anonymous access, then Replace jira-users with the 'Anyone' permission.