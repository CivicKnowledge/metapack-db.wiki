Segments allow multiple resources to be linked together into a single table, such as monthly version of a single dataset. These are identified with names that have different segment numbers ( `Version.Patch` ) , but all other components the same.

For efficiency, segmented datasets should be CSV/Filesystem packages. This allows for updating just the new file. 

# Full / Incremental dumps

When the package holds full and incremental backups:

* Each full dump increments the minor version number and resets the patch number
* Each incremental dump increments the patch number and adds a resource for the incremental file. 

If the package is a Filesystem or CSV package, adding an incremental file should only involve adding a new resource file and updating the metadata.  