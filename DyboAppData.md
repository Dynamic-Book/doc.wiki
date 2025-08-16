* Data saved in a tree of directories in ``DyboApp/resources/data``. This path is the **root** of the DyboApp's data. In the application the root is known by ``DySystem userDataPath``
* In **root** are found:

  * the file ``data.obj``, a tree of Smalltalk objects of the general user data (identity, classes, students, courses, topics, agenda description with time slot and days off and , etc.)

  * the schools' directory for each one set in the user data (Settings tool), named after the school name. Invalid chars of the school name are converted to #. For example ``CO Foron`` converted to ``CO#Foron``

  * the directory ``tasks`` enumerates in distinct directory, the data of the assigned tasks (written notes). Each directory contains a ``doc.dat``

* In each school directory, the documents file are spread in sub directories structured as: ``SchoolName/ClassGroup/Lesson/Topic/TimeStamp``. For example:

   * ``CO#Foron/1022/Mathématiques/Calcul#littéral/2025-08-16-19h30m45s``

   * The time stamped directory contains the document files. A mandatory ``doc.obj``, tree of Smalltalk objects representing the pages' document -- sheets, written notes, interactive morphs. An optional annotated pdf document and its JPEG previews.