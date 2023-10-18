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
| Purchase Date    | 
| Item Description | 
| Make | Tag
| Model
| Serial #
| Value
| Comment   
| one or more tags 
| photos

## ItemsListActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Displays each item’s Purchase date, Description, Value, Tags, make and mode | items
| totals estimated value of SHOWN items in list of items | tags
| Request item list be sorted from ItemDBConnector (sort by tags, <br/>date, description, make, or value) | ItemDBController
| Create a filter request to ItemDBController for certain tags, make, <br/>date range, description keywords
| Navigate   to edit activity | |
| Bulk Delete items | |
| Navigate to Add activity | |
--





| filter by tags



## ItemEditDeleteActivity
| Responsibilities | Collaborators |
| ----------------------------------------------------------------------- | ------------- |
| Displays an items date of purchase or acquisition, brief description, <br/>make, model, serial number (if applicable), estimated value, comment,<br/>    Scanner tags, and photos | ItemListActivity
| Populates screen with the selected items info | Scanner|                                                       


## ItemAddActivity
| Responsibilities | Collaborators |
| ----------------------------------------------------------------------- | ------------- |
| Add date of purchase or acquisition, brief description, make, model, <br/>serial number (if applicable), estimated value, comment, tags for item | ItemListActivity
| Request Item to be added | Scanner|  
||ItemDBController|

##ItemDBController
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Update Item list when operations are performed | ItemArrayAdapter
| Performs DB query for Item deletion||
| Performs DB query for Item Edit||
| Performs DB query for Item Addition||
| Sorts current item list with sort request ||
| Filters current item list with filter request ||
| Data validation for DB writes ||

##ItemDB
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Read Items from Firebase      | ItemDBController |
| Write new objects to firebase | ItemDBConnector |
| Deleted items from DB

##ItemDBConnector
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Inializes DB      | ItemDBController |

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
     

