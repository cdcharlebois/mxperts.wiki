
Sometimes you know of a great module but it's been created in a newer version of the Mendix modeler. This tutorial will help you change the version of the _.mpk_ so you can use it in your version\*

> \* note that the functionality is different between versions, so don't expect any module to work seamlessly in any version 🤓 

### Description

1. An _mpk_ file is just a zipfile that contains the _mpr_.  So to get access to the modeler part of a module export you can unzip the _mpk_.  The `mpk` contains a normal project directory with an _mpr_.

    [[images\/change-modeler-mpk-version/unzip2.png]]

2. Open the _mpr_ with a sqllite editor. there is a table called **metadata** or something similar, that table has I think 3 fields. Two of them are version numbers: 
    + Field1:  6.9.0    
    + Field2:  6.9.0.4534213  (the last nr is the unique build nr).  

    [[images//change-modeler-mpk-version/unzip.png]]

3. To reset that just change the fields to respectively  6.5.0 and 6.5.0.0   (or whatever version you want to make it) 

    [[images/change-modeler-mpk-version/change.png]]



### Further Work

### Used By
