# CRC Cards

## User
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Household and user details | UserProfile |
| manage items | Items
| manage itemslists | ItemsListActivity
||| ItemDB 

## UserProfile
| Responsibilities                                 | Collaborators |
| ------------------------------------------------ | ------------- |
| store and validate user details(like username)   | User |

## Item
| Responsibilities | Collaborators          |
| ---------------- | ---------------------- |
| Purchase Date    | ItemsListActivity      |
| Item Description | ItemDB                 |
| Make              | ItemEditDeleteActivity |
| Model            | ItemAddActivity        |
| Serial #         | Tag       |
| Value            
| Comment   
| one or more tags 
| photos
| UUID

## ItemsListActivity
| Responsibilities                                                                                          | Collaborators    |
| -------------------------------------------------------------------------------------------------------   | ---------------- |
| Displays each item’s Purchase date, Description, Value, Tags, make and model                              | Item             |
| totals the estimated value of SHOWN items in the list of items                                            | ItemDBController |
| Request item list be sorted from ItemDBConnector (sort by tags, <br/>date, description, make, or value)   |                  |
| Create a filter request to ItemDBController for certain tags, make, <br/>date range, description keywords |                  |
| Navigate to edit activity                                                                                 |                  |
| Bulk Delete items (request to ItemDBController                                                            |                  |
| Navigate to Add activity                                                                                  |                  | 



## ItemDetailsActivity
| Responsibilities | Collaborators |
| ----------------------------------------------------------------------- | ------------- |
| Displays an items date of purchase or acquisition, brief description, <br/>make, model, serial number (if applicable), estimated value, comment,<br/>     tags, and photos | ItemDBController
| Populates screen with the selected item's info | |  
| Makes requests to ItemDBController to edit/delete an item || Item                                                     


## AddEditItem
| Responsibilities | Collaborators |
| ----------------------------------------------------------------------- | ------------- |
| Add/Edit date of purchase or acquisition, brief description, make, model, <br/>serial number (if applicable), estimated value, comment, tags, photos for item | Item
| Request Item to be added | Scanner|  
| Makes requests to ItemDBController to add an item | ItemDBController |


## ItemDBController
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Update Item list when operations are performed | ItemDBConnector
| Performs DB query for Item deletion|| Item
| Performs DB query for Item Edit|| ItemAddActivity
| Performs DB query for Item Addition|| ItemEditDeleteActivity
| Sorts current item list with sort request ||
| Filters current item list with filter request ||
| Data validation for DB writes ||

## ItemDB
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Read Items from Firebase      | ItemDBController |
| Write new objects to firebase | ItemDBConnector |
| Deleted items from DB

##ItemDBConnector
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Initializes DB   | ItemDBController |

## Photos
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Attach photos to items | Item |
| Store and manage photos
| Access and select from gallery |

## Scanner
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| convent images into Item objects | items |
| Scan barcodes | |
| Scan ||

## Tags
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define tags | items |
| Store and and manage tags | |




