This page describes contents of `CONFIG.YAML` file, which can be found at root directory of PHP-Movic. Generally, there is no order of those settings. So, you can rearrange them in your way.

| Content                                             |
|-----------------------------------------------------|
| [1. General configuration](#general-configuration)  |
| [2. Database configuration](#database-configuration)|

# General configuration
This part contains configuration which is general for whole application.

## DateFormat    
Syntax: `DateFormat: "<format>"`    
Parameters:    
- `<format>`: Format string.    

Sets format of date and time used across whole application. For format string options, see [date format](https://github.com/byte98/PHP-Movic/wiki/Date-format) wiki page.

# Database configuration
This part is dedicated to configuration of database. As this file contains database password in plain text, is really important to hide this file from public distribution.

## DatabaseHost
Syntax: `DatabaseHost: "<hostname>"`    
Parameters:    
- `<hostname>`: Name or IP address.    

Sets name or address of machine with running database service. To this machine will application connect for executing database queries.

## DatabaseName    
Syntax: `DatabaseName: "<database>"`    
Parameters:    
- `<database>`: Name of database.

Sets name of database on database server which will be used by application and to which application will connect to.

## DatabaseUser    
Syntax: `DatabaseUser: "<user>"`    
Parameters:    
- `<user>`: Name of user.

Sets name of user used to connect to the database. When configuring this setting, please keep in mind, that this user needs permission to actually perform queries.

## DatabasePassword    
Syntax: `DatabasePassword: "<password>"`    
Parameters:    
- `<password>`: Password in plain text.

Sets password of [database user](#databaseuser) used for connecting to the database.