With the introduction of annotations in PHP 8.0 this library is migrating towards preferring the use of those to describe table behaviours which can alter the way SQL gets generated. This is a small example that shows a class that models the `Users` table in the database.

```php
namespace Local\Test;

use Nether\Database\Meta;

#[Meta\TableClass(Name: 'Users')]
class User {

	#[Meta\TypeIntBig(Unsigned: TRUE)]
	#[Meta\PrimaryKey]
	public int
	$ID = 0;

	#[Meta\TypeVarChar(Size: 32)]
	public string
	$Name = '';

}
```

With that class annotated as such the SQL to create that table can now be generated automatically, and also executed against a server if desired.

```shell
bob@techweb1:/opt/web-dev git:master $ netherdb sql-create Local\\Test\\User
```

```sql
CREATE TABLE `Users` (
        `ID` BIGINT UNSIGNED,
        `Name` VARCHAR(32),
        PRIMARY KEY (`ID`) USING BTREE
)
CHARSET=utf8mb4
COLLATE=utf8mb4_general_ci
ENGINE=InnoDB
```
