The command line interface (CLI) is written in Java and is intended for administration and batch issues.

# Prerequisites
* Installation of Jave Runtime Environment [JRE 8](https://java.com/download/)
* Running instance of [CouchDB](http://couchdb.apache.org/)
* Configuration of the database connection (see [[Configuration File|Command Line Interface (CLI)#configuration-file]])

# Usage
## `myarchive [command] [options] [file [file2] ...]`  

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

### `import -database <name> [file [file2] ...]`         
Imports documents into the database.  
The specified path for the file(s) can contain wildcards (e.g. `/dir/*.jpg`).  
The filename of the document is used to set the initial title of the document.   
All imported documents are presented by the [[web interface]] as _New_, so they can easily be tagged with keywords and assigned a meaningful name.

Optional options:

`-date [[DD.]MM.]YYYY`

Sets the reference date for the imported document to the specified date. Default is the current date at the time of import.  
It is possible to omit the day of month or day and month, e.g. `-date 05.2016` sets the import date to 01.05.2016 and `-date 2016` sets the import date to 01.01.2016. The reference date of the document can be used as a search criteria!

This option is useful for example to import all invoices for a given month at the end of the year.

`-keep`

Prevents the importer to locally delete the documents after a successful import into the database.  
The default behavior is to delete the documents!

`-tags tag[,tag2,...]`

Sets the given keywords for all imported documents (e.g. `-tags recipe,cake`).

### `purge -database <name>`          
Removes all documents that have been marked by the [[web interface]] as _Canceled_ (to be deleted) from the given database.

### `export -database <name>`         
Exports images and metadata from the given database.

### `info -database <name>`           
Prints out system and database status information.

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