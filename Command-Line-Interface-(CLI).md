The command line interface (CLI) is written in Java and is intended for administration and batch issues.

# Prerequisites
* Installation of Jave Runtime Environment [JRE 8](https://java.com/download/)
* Running instance of [CouchDB](http://couchdb.apache.org/)
* Configuration of the database connection (see [[Configuration File|Command Line Interface (CLI)#configuration-file]])

# Usage
## `myarchive [command] [options] [file [file2 [file3] ...]]`  

## Common Options
### `-help`
Prints out help for the specified command.

### `-database <name>`
Specifies database for the command.  

## Commands

### `help`           
Prints out available commands.

### `init -database <name>`           
Initializes a new database with the given name.

`import`         
imports given files into database

`purge`          
removes canceled documents from a given database

`export`         
exports images and metadata from a given database

`info`           
prints out system and database status information

## Configuration file
Some general options have to be configured in the properties file `myarchive.properties`.

### URL of CouchDB
`couchdb.url=<URL>`

e.g. `couchdb.url=http://localhost:5984`

### Login for CouchDB
`couchdb.username=<user>`
`couchdb.password=<password>`

The specified user must have admins access to create or delete databases.  
For all other commands members access is sufficient.

### Size of the thumbnail images
`thumbnail.size=<size in pixels>`

Optional, default size is 80 pixels.