# Description

This extension is for applications using the "Eclipse Link" framework (org.eclipse.persistence).
It will parse @Table and @NamedQuery annotations in Java files to try and create SQL Named Queries and links to database tables.

# What results can you expect?

This extension will create some artifacts and links as described below. 

## Links 
* Entity Java Class -> Database Table: based on the @Table annotations found in the code

## Objects 
* SQL Named Queries: based on the @NamedQuery annotations found in the code

Furthermore, the CAST Analysis will automatically parse the SQL source code contained in the SQL Named Queries created by this extension. This will leasd to the creation of links from the SQL Named Queries to the used database artifacts (tables, views ...etc).

# Resources
The extension is based on and plyj (https://github.com/musiKk/plyj).
