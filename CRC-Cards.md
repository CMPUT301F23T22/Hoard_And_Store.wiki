# CRC Cards

## Owner

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| add an item to my items | Item |
| edit items 
| update items
| veiw items 
| delete items 
|


## Item

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Purchase Date    | Tag           |
| Item Description
| Make
| Model
| Serial #
| Value
| Comment    

## Tags
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| filter tags      | Item          |
| sort tags

## ItemListActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display the item information

## ItemArrayAdapter
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Keeps a list of all Items | Item
| | ItemListActivity |
| | ItemDB |

## ItemDBController
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| | |

## ItemDB
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Creates new Item with description, make, model, Serial #, value, comment | ItemDBConnector |
| Update item information |
| Deletes item |


## ItemDBConnector
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Creates new Item with description, make, model, Serial #, value, comment | ItemDBConnector |
| Update item information |
| Deletes item |

## Scanner
| Responsibilities | Collaborators |
| ---------------- | ------------- |

## Scanner
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| convent images into Item objects | |
| Scan barcodes | |
| Scan ||
     

