Adding a new search condition to FileSharper is relatively simple.  It typically only requires you to add two classes: one implementing `ICondition` and one with public properties for any parameters used by the condition.  It's not necessary to add anything manually to the user interface; FileSharper uses reflection to build a user interface at runtime for any conditions it finds in the FileSharperCore assembly.

This tutorial will walk through the process of adding a "File Date" condition from scratch.  (This condition already exists in the repository but will be recreated for purposes of explanation.)

