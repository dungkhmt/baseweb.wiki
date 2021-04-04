# Backup and restore
* Pay attention to backup your database frequently

In order to to that you can use contab schedule task:
```
0 0,6 * * * /home/ubuntu/backupscript.sh
```
In this contab config, the script named _backupscript.sh_ will be run At minute 0 past hour 0 and 6.

If you want to check contab time config go [here](https://crontab.guru/#0_0,6_*_*_*)
## postgres 
### backup
a Sample command:
```
docker exec -e PGPASSWORD=postgres-password -i container-name pg_dump -U postgres-user database-name > backup-dms.sql
```
by which:
* container-name is the postgre's container name.
* postgres-user is the postgres's user name
* database-name is the database name.
* backup-dms.sql is the backup file name.
### restore
a Sample command:
```
docker exec -e PGPASSWORD={put_password_here} -i baseweb_db_1 psql -U postgres -d dms  < backup-dms_200321.sql
```
by which:
* baseweb_db_1 is the postgre's container name.
* postgres is the postgres's user name
* dms is the database name.
* backup-dms_200321.sql is the backup file name.
Notice: Pay attention to the direction of Is less than and Is great than character.
## mongodb
### backup
```
mongodump --out=/data/backup/
```
After you run this command, you dump data will be store inside mongo's container. Using command `docker cp` copy it to the host machine.
### restore
You should coy your backup to mongo's container and run the command below:
```
mongorestore dump-2013-10-25/

```
By which:
* dump-2013-10-25 is backup's folder 

_**Please check the 'deploy' branch, in which I put some sample configuration file.**_

Documentation:
1. https://docs.mongodb.com/manual/tutorial/backup-and-restore-tools/#basic-mongodump-operations
2. https://www.postgresql.org/docs/9.1/backup.html