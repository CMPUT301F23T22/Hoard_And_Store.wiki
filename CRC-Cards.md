# CRC Cards

## Owner

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Household and owner details | UserProfile |
| manage items | Items
| manage itemslists | itemslists 

## UserProfile
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| store and validate user details(like username) | owner |


## Item

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Purchase Date    | Photos
| Item Description | Scanner
| Make | Tag
| Model
| Serial #
| Value
| Comment   
| one or more tags 
| photos

## itemslists 
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| store and manage a list of items | items
| totals estimated value of SHOWN items in list of items | tags
| filter items list by (data range, description keywords, make)
| sort the list of items based on various criteria.
| sort by tags
| filter by tags


## ItemListActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display the item information | ItemArrayAdapter

## ItemArrayAdapter
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Keeps a list of all Items | ItemCatagory
| | ItemListActivity |
| | ItemDB |



## Tags
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| filter tags      | Item          |
| sort tags
| store and manage define tags
| assign or remove tags to/from items

## Photos
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| attach photos to items      | Item          |
| store and manage photos
| (maybe photo to search for items?)


## Scanner
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| convent images into Item objects | items |
| Scan barcodes | |
| Scan ||
     

