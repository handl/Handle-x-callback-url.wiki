Welcome to the Handle-x-callback-url wiki!

# saveTask

    handle://x-callback-url/saveTask?title=hello%20world

**Parameters**

* **id**: String  
    If this exists, it will attempt to update the task with this id. Otherwise, it will create a new task.
* **title**: *String* (required)  
    The title of the to-do.
* **reminder**: <"Today", "Tomorrow", "This Weekend", "Next Week", "Next Weekend", *DateTime*, *String*>  
    If this is a string, it will look for locations with the specified name.
* **dueDate**: *DateTime*  
    The due date of the to-do.
* **project**: *String?*  
    The name of the project to assign the task to.
* **delegateTo**: *String*  
    Email address of user to delegate to.
* **notes**: *String?*

**Result**

* **results**: *Dictionary*
    * TODO **taskID**: *String*
        The ID of the to-do that was created.
    * TODO **warnings**: *Array of Strings*
        List of warning(s) (e.g. if there was an error parsing reminder)

# getItems

    handle://x-callback-url/getItems?list=earlier

**Parameters**

* **list**: <"today", "earlier", "future", "unscheduled", "pastDue"> (default = "today")  
    The name of the list to return.

**Result**

* **results**: *Dictionary*
    * **items**: *Array of Dictionary*
        * **id**: *String*
        * **type**: <"task", "project">
        * **title**: *String*
        * **reminderDate**: *Date?*
        * **reminderLocation**: *String?*
        * **dueDate**: *Date?*
        * **delegatees**: *String?*
        * **notes**: *String?*
        * **project**: *String?*
