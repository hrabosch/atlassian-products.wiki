**-Xms2G -Xmx2G**
Selects the initial and maximum memory sizes available to the JVM, respectively. These values are used for the JVM heap, which reserves memory for the directory server and its database (DB) cache (or caches if more than one). Increasing the amount of memory available can improve performance, but increasing it to too high a value can have a detrimental effect in the form of longer pauses for full garbage collection runs. Add by 512m blocks.

**JIRA_MAX_PERM_SIZE**
Add by 128m blocks.