## **Backup types :**
## 1. Physical backup
## 2. Logical backup

## **Physical backup (Block by Block)** - spfile, control file, datafile, archivelog

## **Logical backup (SQL statements)** - Tablespace, schema, table, full

## **Physical backup**
## 1. **OS Level** - In this, we are taking backup of each file individually from OS level.

## 2. **RMAN** - Recovery Manager (hot backup)
## It is tool/utility

## spfile

## controlfile

## datafile

## archivelog file

## full

## full plus archivelog

## level 0 + tag

## level 1 (incremental backup)


## **To check, whether archive mode is enabled or not.**

## 1st way

<img width="732" height="177" alt="image" src="https://github.com/user-attachments/assets/af7efaf0-3811-48fd-8787-39048b815a0d" />



## 2nd way

<img width="490" height="133" alt="image" src="https://github.com/user-attachments/assets/69ee5296-fd6b-45c1-8bb4-707cfbf298cd" />


## If the database is disabled, we need to enabled, then only the RMAN will work in taking backup.

## **To disable archive mode,**

## First we need to down the database

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


## Then start the database in MOUNT mode.

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />


## Then open the database, after that we can confirm, if the archive mode is disabled or not.

<img width="740" height="377" alt="image" src="https://github.com/user-attachments/assets/0b25379b-d6fb-417e-bebe-e738873dc89a" />


## **To enable archive mode,**

## First we need to down the database

<img width="356" height="105" alt="image" src="https://github.com/user-attachments/assets/95900618-c2c2-4a0f-b301-b48dc2dfcea7" />


## Then start the database in MOUNT mode.

<img width="982" height="252" alt="image" src="https://github.com/user-attachments/assets/8fe9410c-a4af-4b13-932c-411015e3d4dc" />

## Then open the database, after that we can confirm, if the archive mode is enabled or not.

<img width="732" height="402" alt="image" src="https://github.com/user-attachments/assets/51305c03-b10b-4719-9939-6adef51d41e5" />


## **To check if any backup is available or not.**

## First way

<img width="1267" height="713" alt="image" src="https://github.com/user-attachments/assets/e4471642-28b0-4f8a-aa2c-09e46fcff7cc" />


## Second way

<img width="997" height="512" alt="image" src="https://github.com/user-attachments/assets/b7a2bbd0-f995-459b-b33d-80c5ce76b1ff" />


## **To delete already backup files.**

<img width="1566" height="731" alt="image" src="https://github.com/user-attachments/assets/d2d6f6a3-5d50-4d8c-aff9-5c18e66dc09f" />


## **To take full backup with archivelog.**

<img width="725" height="715" alt="image" src="https://github.com/user-attachments/assets/facb9872-2238-4d6f-8b94-52bfc3cbd009" />



# **How to restore spfile.**

## First lets determine the location of spfile.

<img width="877" height="158" alt="image" src="https://github.com/user-attachments/assets/a4a359e9-1d75-465e-9238-756ae5df7c66" />

<img width="743" height="372" alt="image" src="https://github.com/user-attachments/assets/bfc513e9-3c2a-4919-9e09-f8e26e1cfdf7" />


## Lets down the database and delete the spfile and pfile.

<img width="326" height="125" alt="image" src="https://github.com/user-attachments/assets/dea129e8-ce44-4607-87e5-3b61e2384775" />


<img width="598" height="23" alt="image" src="https://github.com/user-attachments/assets/dcf68760-551f-4880-9277-3408d4cc475d" />


## To verify deleted file,

<img width="745" height="308" alt="image" src="https://github.com/user-attachments/assets/f230999b-76b3-4839-a9a7-39e5375462e2" />
