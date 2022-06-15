# SQLite

is an in-process library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine.

## Installation
> Install SQLite on Windows
Step 1 − Go to [SQLite download page](https://www.sqlite.org/download.html), and download precompiled binaries from Windows section.
Step 2 − Download sqlite-shell-win32-*.zip and sqlite-dll-win32-*.zip zipped files.
Step 3 − Create a folder C:\>sqlite and unzip above two zipped files in this folder, which will give you sqlite3.def, sqlite3.dll and sqlite3.exe files.
Step 4 − Add C:\>sqlite in your PATH environment variable and finally go to the command prompt and issue sqlite3 command, which should display the following result.

## SQLite Statements
All the SQLite statements start with any of the keywords like SELECT, INSERT, UPDATE, DELETE, ALTER, DROP, etc., and all the statements end with a semicolon (;).

## SQLite Storage Classes
Each value stored in an SQLite database has one of the following storage classes : 
- NULL
The value is a NULL value.
- INTEGER
The value is a signed integer, stored in 1, 2, 3, 4, 6, or 8 bytes depending on the magnitude of the value.
- REAL
The value is a floating point value, stored as an 8-byte IEEE floating point number.
- TEXT
The value is a text string, stored using the database encoding (UTF-8, UTF-16BE or UTF-16LE).
- BLOB
The value is a blob of data, stored exactly as it was input.

## Syntax

> Create Database
```
$sqlite3 DatabaseName.db
```
Create a new database <testDB.db>, then SQLITE3 statement would be as follows : 
```
$sqlite3 testDB.db
SQLite version 3.7.15.2 2013-01-09 11:53:05
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite>
```
You will use SQLite .quit command to come out of the sqlite prompt. ```sqlite>.quit```

> ATTACH Database
is used to select a particular database, and after this command, all SQLite statements will be executed under the attached database.
Syntax : 
```
ATTACH DATABASE 'DatabaseName' As 'Alias-Name';
```
If you want to attach an existing database testDB.db, then ATTACH DATABASE statement would be as follows : ```sqlite> ATTACH DATABASE 'testDB.db' as 'TEST';```

```sqlite> .database``` to display attached database.

Reference :
> https://www.tutorialspoint.com/sqlite/sqlite_syntax.htm
