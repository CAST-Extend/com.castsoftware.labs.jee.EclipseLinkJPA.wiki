# Description

This extension is for applications using the "Eclipse Link" framework (org.eclipse.persistence).
It will parse @Table and @NamedQuery annotations in Java files to try and create SQL Named Queries and links to database tables.
Links created by the extension: 
     - Entity Java Class -> Database Table: based on the @Table annotations found in code
Artifacts created by the extension: 
     - SQL Named Queries: based on the @NamedQuery annotations found in code

Furthermore, the CAST Analysis will automatically parse the source SQL source code contained in the SQL Named Queries artifacts created by this extension. As a consequenc, links from the SQL Named Queries to the database will also get created.

The extension is based on and plyj (https://github.com/musiKk/plyj).
