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

## AddEditItem
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage the user interface for adding or editing an item | CustomDatePicker, Item, ItemDBController, TagDBController |
| Handle date picking for item acquisition | DatePickListener |
| Validate and create new item entries or update existing ones | - |

## CustomDatePicker
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Provide a custom date picker interface | DatePickListener |

## DatePickListener
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define the onDatePicked method that must be implemented by listeners | - |

## DataLoadCallBackTag
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define the onDataLoaded method for when tag data is loaded | - |

## DataLoadCallbackItem
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define the onDataLoaded method for when item data is loaded | - |

## DetailsActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Display selected item details | Item |
| Handle the result of item edits | - |

## FilterCriteria
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Store and manage filter criteria for item searches | Tag |


## ItemAdapter
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage the display of items in a list | ItemAdapterListener, SelectionModeCallback, SumCallBack, ViewHolder |
| Handle selection and filtering of items | - |

## ItemAdapterListener
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define the onEstimatedValueChanged method to be implemented by listeners | - |

## SelectionModeCallback
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define selection mode change behaviors | - |

## SumCallBack
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define behaviors when the sum of item values changes | - |

## ViewHolder
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Bind item data to the view | - |

## SortActivity
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage the user interface for sorting items | ItemDBController, FilterCriteria, ItemAdapter, SortAdapter |

## SortAdapter
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage the sorting options in the sort activity | FilterCriteria, SortViewHolder |

## SortViewHolder
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Bind sort data to the view | - |

## SortComparator
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Define a comparator for sorting items | - |


## Tag
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Represent the properties and behaviors of a tag | Item |

## TagAddEdit
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage the user interface for adding or editing tags | TagDBController |

## TagDB
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Perform database operations related to tags | TagDBController |

## TagDBController
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Manage interactions between the app and the database for tags | TagDB |


