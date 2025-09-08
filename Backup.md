## **Backup types :**
1. Physical backup
2. Logical backup

**Physical backup (Block by Block)** - spfile, control file, datafile, archivelog

**Logical backup (SQL statements)** - Tablespace, schema, table, full

## **Physical backup**
1. **OS Level** - In this, we are taking backup of each file individually from OS level.

2. **RMAN** - Recovery Manager (hot backup)

It is tool/utility

spfile,
controlfile,
datafile,
archivelog file,
full,
full plus archivelog,
level 0 + tag,
level 1 (incremental backup)


## **To check, whether archive mode is enabled or not.**

**1st way**

<img width="732" height="177" alt="image" src="https://github.com/user-attachments/assets/af7efaf0-3811-48fd-8787-39048b815a0d" />


**2nd way**

<img width="490" height="133" alt="image" src="https://github.com/user-attachments/assets/69ee5296-fd6b-45c1-8bb4-707cfbf298cd" />


**If the database is disabled, we need to enabled, then only the RMAN will work in taking backup.**

## **To disable archive mode,**

**First we need to down the database**

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


**Then start the database in MOUNT mode.**

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />


**Then open the database, after that we can confirm, if the archive mode is disabled or not.**

<img width="740" height="377" alt="image" src="https://github.com/user-attachments/assets/0b25379b-d6fb-417e-bebe-e738873dc89a" />


## **To enable archive mode,**

**First we need to down the database**

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


**Then start the database in MOUNT mode.**

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />

**Then open the database, after that we can confirm, if the archive mode is enabled or not.**

<img width="732" height="402" alt="image" src="https://github.com/user-attachments/assets/51305c03-b10b-4719-9939-6adef51d41e5" />


## **To check if any backup is available or not.**

**First way**

<img width="1267" height="713" alt="image" src="https://github.com/user-attachments/assets/e4471642-28b0-4f8a-aa2c-09e46fcff7cc" />


**Second way**

<img width="997" height="512" alt="image" src="https://github.com/user-attachments/assets/b7a2bbd0-f995-459b-b33d-80c5ce76b1ff" />


## **To delete already backup files.**

<img width="1566" height="731" alt="image" src="https://github.com/user-attachments/assets/d2d6f6a3-5d50-4d8c-aff9-5c18e66dc09f" />


## **To take full backup with archivelog.**

<img width="725" height="715" alt="image" src="https://github.com/user-attachments/assets/facb9872-2238-4d6f-8b94-52bfc3cbd009" />



# **How to restore spfile.**

**First lets determine the location of spfile.**

<img width="877" height="158" alt="image" src="https://github.com/user-attachments/assets/a4a359e9-1d75-465e-9238-756ae5df7c66" />

<img width="743" height="372" alt="image" src="https://github.com/user-attachments/assets/bfc513e9-3c2a-4919-9e09-f8e26e1cfdf7" />


**Lets down the database and delete the spfile and pfile.**

<img width="326" height="125" alt="image" src="https://github.com/user-attachments/assets/dea129e8-ce44-4607-87e5-3b61e2384775" />


<img width="598" height="23" alt="image" src="https://github.com/user-attachments/assets/dcf68760-551f-4880-9277-3408d4cc475d" />


**To verify deleted file,**

<img width="745" height="308" alt="image" src="https://github.com/user-attachments/assets/f230999b-76b3-4839-a9a7-39e5375462e2" />


**If we try to start the database, it won't start.**

<img width="1090" height="93" alt="image" src="https://github.com/user-attachments/assets/51bf2f69-4f71-4d58-8ae0-352e7dcb8883" />


## In this case, we need to Restore spfile

**FIrst we need to enter into RMAN**

<img width="851" height="188" alt="image" src="https://github.com/user-attachments/assets/1fa546b0-478f-489e-b495-55b27684805f" />


**Then in RMAN, we need to startup database till nomount mode, it will then create temporary instance for recovery, because RMAN is powerful tool.**

<img width="1090" height="362" alt="image" src="https://github.com/user-attachments/assets/00902076-cab7-410e-a0d4-4b8a2ea40a2c" />


**Now, restore the spfile file from the backup file**

<img width="1620" height="267" alt="image" src="https://github.com/user-attachments/assets/f47c50fc-cc12-496f-8cf1-b04c01125162" />


**We can now able to start the database, first lets shutdown from RMAN and then start the database, it will work.**

<img width="308" height="196" alt="image" src="https://github.com/user-attachments/assets/16d072b2-8cce-460c-ab17-aba7db81cbbd" />


<img width="825" height="271" alt="image" src="https://github.com/user-attachments/assets/3d630153-c251-462e-b52b-9d14bd67e5ff" />


# **How to Restore Controlfile**

**First let's remove/delete both the control files.**

**For removing of control01.ctl,**

<img width="896" height="525" alt="image" src="https://github.com/user-attachments/assets/ff6c5b6e-ddfe-44b8-b6e0-0a21a3a183b0" />

<img width="538" height="28" alt="image" src="https://github.com/user-attachments/assets/6f3ef177-a9de-4d39-8424-153dc6475cd5" />

<img width="880" height="450" alt="image" src="https://github.com/user-attachments/assets/f1b0970e-9f5a-4f4a-ae33-ee5174cf8ed7" />


**For removing of control02.ctl**

<img width="866" height="227" alt="image" src="https://github.com/user-attachments/assets/5be66555-1041-4f51-8eeb-d4cff9870d8f" />

<img width="541" height="23" alt="image" src="https://github.com/user-attachments/assets/5701bd93-1e7a-4e81-91f1-b65e70c4878e" />

<img width="775" height="151" alt="image" src="https://github.com/user-attachments/assets/52d020b6-1158-4b08-a2a0-a2bba0a0f00b" />


**Now lets try to start the database without controlfiles, it will give error.**

<img width="990" height="262" alt="image" src="https://github.com/user-attachments/assets/4d9d6a13-9516-43b7-83e5-940bd7b6751b" />

**Connect to RMAN for backup of these controlfiles.**

<img width="997" height="212" alt="image" src="https://github.com/user-attachments/assets/1720e601-268f-4d03-91f8-5423258e1ece" />

**First we need to restore controlfiles from autobackup directory.**

<img width="1665" height="312" alt="image" src="https://github.com/user-attachments/assets/f3da3d0b-8969-42dd-94dd-319d5fc1262b" />

**Then alter database to MOUNT mode.**

<img width="377" height="116" alt="image" src="https://github.com/user-attachments/assets/2921a514-c456-4d79-a2a3-f3fd56381c23" />

**Then restore and recover database.**

<img width="1376" height="751" alt="image" src="https://github.com/user-attachments/assets/55702565-00ff-434f-bc3a-5fdc58ae0a60" />

<img width="1912" height="676" alt="image" src="https://github.com/user-attachments/assets/add4e036-2f9c-4c3b-8841-d2d40869aa5c" />


**Now alter database to OPEN with resetlogs.**

<img width="473" height="97" alt="image" src="https://github.com/user-attachments/assets/ed20e608-8fa9-480a-ac24-b6e51c63590a" />

**We have now successfully restore controlfiles.**


# **How to Restore and Recover Datafiles.**

**IF all the files got deleted.**

<img width="885" height="522" alt="image" src="https://github.com/user-attachments/assets/9fdd4d25-ccb9-4f67-8961-c6ed86e45c3a" />

<img width="497" height="22" alt="image" src="https://github.com/user-attachments/assets/2b4a368d-c6b5-4198-8419-efe3f9a751ee" />

<img width="860" height="231" alt="image" src="https://github.com/user-attachments/assets/6bb08778-7e96-43ee-bd4f-2090e0be6ba0" />


**To restore.**

**First enter into RMAN tool.**

<img width="998" height="206" alt="image" src="https://github.com/user-attachments/assets/f092af49-37c8-423a-b129-9581a2ca0b8e" />

**Startup to MOUNT mode.**

<img width="610" height="292" alt="image" src="https://github.com/user-attachments/assets/e43cda43-5cd4-4b86-9159-b7dc384be9ac" />

**We can now restore and recover datafiles.**

<img width="1906" height="532" alt="image" src="https://github.com/user-attachments/assets/542942e2-3549-4526-941a-42065f0409d8" />

<img width="1907" height="613" alt="image" src="https://github.com/user-attachments/assets/0d2e06c7-d1f8-4052-bcdc-7884a640a86a" />


**At last we can alter database to OPEN.**

<img width="368" height="228" alt="image" src="https://github.com/user-attachments/assets/697f5deb-8ca3-41e9-a11a-081eb9684d19" />

**We have now successfully restore datafiles.**
