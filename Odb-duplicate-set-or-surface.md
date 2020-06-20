In the case where an Odb has been written to by a post-processing operation you may have difficulty accessing it again from a second post-processing script. You may encounter a `OdbError: Duplicate set or surface name <NAME>` Abaqus Error. The easiest way to overcome this is to combine all post-processing operations into a single script or reverse the order in which you apply post-processing operations (this is only feasible if, in the corrected order, the first script does not modify the Odb but the second one does).

However, this is not always possible.
# Solution
In the situation where the Odb has already been changed by one post-processing operation and you must perform a second, you have to resort to recreating and renaming the set or surface you are attempting to use.