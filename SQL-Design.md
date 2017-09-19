
MetaDB manages these types of tables in a database: 
* Metatab document records
* Resources
* Metatab terms, for storing Metatab documents
* Datasets

The `Terms` table holds terms in similar format to a Metatab document. It is intended to be simply a data store for terms. The Dataset tables have schemas particular to the specific dataset. 

# Doc Table

One table per document. It's basically the Root section of the document.

* Document Identity
* Full document name
* Versionless document name ( name_nv )
* Segmentless document name ( name_nvs )
* Table Prefix
* Name parts:
  * Origin
  * Dataset
  * Version
  * etc. 

# Terms table

The `Terms` table just holds terms and primarily provided a way to store and retrieve them. It does not implement much structure beyond that, so there are no special tables for specific types of terms.

The terms table includes:
* Document Identity
* Term Index ( # of term in document ) 
* Parent term name
* Record term name
* Value
* Name ( May duplicate Value ) 
* Url (May duplicate Value)
* Properties ( as JSON, also includes Name, Url, Value ) 

# Resource Table

There is a record in the datasets table for each installed resource, and their existence is linked to the resource, not to the document that created them, so if a Document is deleted, the resource records will persist until the dataset is removed

* Document Identity
* Full document name
* Resource Name
* Url
* Description
* Schema Name
* Properties ( as JSON ) 

# Loading datasets

When loading a dataset, each document name produces a different document record, not the identity. THe identities can be the same for multiple version. 

If the patch number is different, then there may be  new resources. New resources are added, existing resources are ignored. 



