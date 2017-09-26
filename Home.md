_**myArchive**_ is a simple personal document archive for home use, based on [Apache CouchDB](http://couchdb.apache.org/) and HTML5 (JavaScript and Java)

The archive is intended to store images of documents (scanned or taken by a camera) or documents itself (e.g. PDF). The files are stored in a CouchDB database as documents with attachments. Every document contains a title, keywords/tags, a reference date and a thumbnail image.

The user interface is a HTML5 [[web interface]] which talks directly to the CouchDB via RESTful HTTP, the projects intends to avoid the need for an extra application tier/server. If possible, the CouchDB will be run on a small server like the Raspberry Pi.

For batch imports and configuration issues an extra [[command line interface|Command Line Interface (CLI)]], written in Java is provided.

Another option is a simple Android app for taking pictures and upload them to the archive.
