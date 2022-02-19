With the introduction of annotations in PHP 8.0 this library is migrating towards preferring the use of those to describe table behaviours which can alter the way SQL gets generated. This is a small example that shows a class that models the `Users` table in the database.

```php
namespace Local\Test;

use Nether\Database\Meta;

#[Meta\TableClass(Name: 'Users')]
class User {

	#[Meta\TypeIntBig(Unsigned: TRUE, AutoInc: TRUE)]
	#[Meta\PrimaryKey]
	public int
	$ID = 0;

	#[Meta\TypeVarChar(Size: 32)]
	public string
	$Name = '';

}
```

With that class annotated as such the SQL to create that table can now be generated automatically. The library also uses these annotations to configure Verse objects to work the best as they can for the table in question.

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



# Available Annotations

All of the annotations in Nether\Database are geared towards using named arguments. Prefix and supply the arguments you want, skip the arguments that the defaults are fine for, and give zero regards about the ordering of the arguments. Thusly examples here always prefixing arguments using their name prefix. Most arguments if omitted will default to something *Actually Reasonable, Probably* depending on what database driver is being used.



# Class Annotations

## TableClass

This is the primary annotation that allows the system to work, telling what table this class models.

```php
#[Nether\Database\Meta\TableClass(Name: 'Users')]
class User {
```

**Required Arguments:**
* string Name

**Optional Arguments:**
* string Charset
* string Collate
* string Engine
* string Comment

## InsertIgnore

## InsertUpdate

## InsertReuseUnique

## MultiFieldIndex

# Property Annotations

## PrimaryKey

## ForeignKey

## FieldIndex

## TypeInt

Also: TypeIntTiny, TypeIntSmall, TypeIntMedium, TypeIntBig

## TypeChar

Also: TypeVarChar

## TypeText

