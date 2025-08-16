* Data saved in a tree of directories in ``DyboApp/resources/data``. This path is the **root** of the DyboApp's data. In the application the root is known by ``DySystem userDataPath``
* In **root** are found:

  * the file ``data.obj``, a tree of Smalltalk objects of the general user data (identity, classes, students, courses, topics, agenda description with time slot and days off and , etc.)

  * the top directories of each user's school, named after the school name. Invalid chars of the school name are converted to #. For example ``CO Foron`` converted to ``CO#Foron``

  * the directory ``tasks`` enumerates in distinct directory, the data of the assigned tasks (written notes). Each directory contains a ``doc.dat``