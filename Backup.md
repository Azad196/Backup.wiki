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


To check, whether archive mode is enabled or not.

1st way

<img width="732" height="177" alt="image" src="https://github.com/user-attachments/assets/af7efaf0-3811-48fd-8787-39048b815a0d" />



2nd way

<img width="490" height="133" alt="image" src="https://github.com/user-attachments/assets/69ee5296-fd6b-45c1-8bb4-707cfbf298cd" />


If the database is disabled, we need to enabled, then only the RMAN will work in taking backup.

To disable archive mode,

First we need to down the database

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


Then start the database in MOUNT mode.

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />


Then open the database, after that we can confirm, if the archive mode is disabled or not.

<img width="740" height="377" alt="image" src="https://github.com/user-attachments/assets/0b25379b-d6fb-417e-bebe-e738873dc89a" />


To enable archive mode,

First we need to down the database

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


Then start the database in MOUNT mode.

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />

Then open the database, after that we can confirm, if the archive mode is enabled or not.

<img width="732" height="402" alt="image" src="https://github.com/user-attachments/assets/51305c03-b10b-4719-9939-6adef51d41e5" />



