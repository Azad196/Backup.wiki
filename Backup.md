Backup types :
1. Physical backup
2. Logical backup

Physical backup (Block by Block) - spfile, control file, datafile, archivelog

Logical backup (SQL statements) - Tablespace, schema, table, full

Physical backup
1. OS Level - In this, we are taking backup of each file individually from OS level.

2. RMAN - Recovery Manager (hot backup)
It is tool/utility

spfile

controlfile

datafile

archivelog file

full

full plus archivelog

level 0 + tag

level 1 (incremental backup)



