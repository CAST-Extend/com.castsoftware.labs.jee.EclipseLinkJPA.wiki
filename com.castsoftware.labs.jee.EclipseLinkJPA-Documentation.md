# Description

This extension is for Java applications using the "Eclipse Link" framework (org.eclipse.persistence) and is meant to provide some support of this framework.

# What results can you expect?

The extension will create objects and links as described below. 

## Objects 
* SQL Named Queries: based on the @NamedQuery annotations found in the code.

## Links 
* Entity Java Class -> Database Table: based on the @Table annotations found in the code

Furthermore, based on the SQL contained in the created SQL Named Queries, links to the used database artifacts (tables, views ...etc) will also get created, assuming there is an appropriate dependency available, like for instance a JEE-to-DB one.

Additional configuration steps, like the creation of a custom reference pattern dependency, may be needed so that links targetting the SQL Named Queries get created.

# Compatibility

CAST AIP >= 8.1

# Supported DBMS servers

Developped and tested on CAST Storage Service only.

# Resources
The extension is relying on plyj (https://github.com/musiKk/plyj).
