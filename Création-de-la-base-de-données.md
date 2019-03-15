Docker initialisation (path_to_file is the path corresponding to the sql file)
```
docker cp /path_to_file/database.sql mysql:/database.sql
docker exec -i -t mysql /bin/bash
```
Login to the mysql (where User = username and Password the password in docker)
```
mysql -uUser -pPassword
```

```
create database pense_bet;
use pense_bet;
source /database.sql
```

Verification
```
show databases;
use pense_bet;
show tables;
```