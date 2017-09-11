# Goal

Provide a generic way to archive items into GLPI.
Archiving is a common feature request. For the moment, the current way of achieving it is to create another hierarchy of entities, and to move items in it.

Pros : 
- seperate entity : separate view, not counted in the stats
- standard method, using the current GLPI capabilities

Cons : 
- complex to manage
- need to give users the right to see and transfer assets in the entity
- there's no builtin method to move an asset automatically into the archive

## Proposal 


### New field

Add a new boolean field in each asset table __is_archived__. 
- is_archived = 0 : the item is not archived
- is_archived = 1 : the item is archived

Add a new right to archive items.

### Factorization

It's mandatory to add the new field for each table having a is_deleted field.

Factorize the core to automatically manage is_deleted and is_archive from DBIterator or CommonDBTM.
=> this requires SELECT requests to be processed through DBIterator.

### UI changes

Switch from normal to archive mode but clicking on an icon from the search engine view. Same behavior as for the trash bin.

Questions : 

- how to display deleted content ? (for example deleted tickets on a computer page)


### Impact on plugins

Plugins need to be adapted to handle the archive feature.

- the __uninstall__ plugin should handle archive as an option