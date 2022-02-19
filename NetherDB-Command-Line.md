# sql-create

`netherdb sql-create $class [--database=$alias]`

Given a class name it will be autoloaded and all the relevant attributes will be read to generate the SQL that describes this table. If the `--database` exists and a valid configuration is found, this query will be executed on that server.

```shell
$ netherdb sql-create Local\\Test\\User
```

```sql
CREATE TABLE `Users` (
        `ID` BIGINT UNSIGNED AUTO_INCREMENT,
        `Name` VARCHAR(32),
        PRIMARY KEY (`ID`) USING BTREE
)
CHARSET=utf8mb4
COLLATE=utf8mb4_general_ci
ENGINE=InnoDB
```