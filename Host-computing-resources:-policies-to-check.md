This page is based on running WBM and other models in containers on Penn State University's ROAR computing system.  

Issues and policies discovered that caused problems with containers and WBM include:

1. Does the system automatically mount the local file system to the container environment? 

   ROAR automatically mounts local file systems (example: /r-libs/)

   UNH WSAG servers do not automatically mount local file systems

2. Are old files automatically deleted?

   ROAR automatically deletes files older than 30 days at the top of each hour. This deletes files in a container, regardless of when the container was expanded.
   
