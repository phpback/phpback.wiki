## How to install

1. Download phpback_vXXX.zip
2. Unzip the file content inside the folder you want to install it (example: yourwebsite.com/feedback)
3. Go to yourwebsite.com/feedback and follow the installation instructions.

If you have problems with your installation, please [contact us](http://www.phpback.org/contact) or add an issue here.

## Frequent Installation Issues

##### Error #1: Config file could not be created
> This error means that PHPBack tried to create a database configuration file and it couldn't. Probably there is no permission (chmod 0777) to write inside `application/config/` folder.

> It can be fixed by changes the permissions to chmod 0777 to the config folder.

> If you don't want to change the permissions or it didn't work, you can manually create a file called `database.php` inside `application/config/`

	<?php $active_group = 'default';
	$active_record = TRUE;
	$db['default']['hostname'] = 'YOUR_MYSQL_HOST';
	$db['default']['username'] = 'YOUR_MYSQL_USER';
	$db['default']['password'] = 'YOUR_MYSQL_USER_PASSWORD';
	$db['default']['database'] = 'YOUR_MYSQL_database';
	$db['default']['dbdriver'] = 'mysql';
	$db['default']['dbprefix'] = '';
	$db['default']['pconnect'] = TRUE;
	$db['default']['db_debug'] = TRUE;
	$db['default']['cache_on'] = FALSE;
	$db['default']['cachedir'] = '';
	$db['default']['char_set'] = 'utf8';
	$db['default']['dbcollat'] = 'utf8_general_ci';
	$db['default']['swap_pre'] = '';
	$db['default']['autoinit'] = TRUE;
	$db['default']['stricton'] = FALSE;

##### Error #2: Server connection error
> This is because it could not connect to the mysql server, hostname, username or password could be wrong. Please check these fields.

##### Error #3: Couldn't connect to database
> If you have given a database name, it could not connect to that database, but it could connect to the server. Please, verify this database exists as well as the mysql user's permissions.

##### Error #4: Couldn't create the tables
> The creation of the database tables couldn't be done. The query stored in `install/database_tables.sql` could not be executed.

##### Error #5: You already have a phpback database, please create another manually
> This means there already is a database called `phpback`. Please, create another one (and put it into `MySQL database` input field) or delete this one.

##### Error #6: Could not create database
> `phpback` database couldn't be created by the mysql user you provided. To fix this, create a database manually from your control panel and put it in the `MySQL database` input field.


_**If you have another issue, please contact us via our website or open a github issue.**_