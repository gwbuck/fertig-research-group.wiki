Abaqus does not provide exceptions for many (**many**) of the methods you may want to handle an error from. This can make handling errors in an automatic way (that doesn't end a series of analyses in a bad spot) difficult.

* Check the [Abaqus Scripting Reference Guide](https://help.3ds.com/2019/english/DSSIMULIA_Established/SIMACAEKERRefMap/simaker-c-ov.htm?ContextScope=all&id=50ac8ffe28964b44ac6109674814fe26#Pg0) for the method you want handled to ensure that Abaqus does not throw an exception for it. If it does, write a `try:` `except` block to handle it.
* Otherwise you will have to check one of a number of log files for a specific string, all depending on which error you are trying to handle. The example below is for the common case of an analysis error resulting from a `Job.submit()` call.
# Example
Most FEA errors in Abaqus (for instance, if an analysis doesn't converge) result in one or more lines printed to the Abaqus terminal that say something like `Error in job <name>: ...` This is essentially an "exception" thrown by the job object's `submit()` method, even if the scripting language doesn't provide it as such. We can work around this by checking the end of the job's `.sta` file with a statement like this:

```python
with open(statusFile) as rfile:
    line = rfile.readlines()[-1]
```

Then, check whether `line` matches the error string we are trying to handle and set an exception flag based on it using an `if` `else:` statement:

```python
if line == ' THE ANALYSIS HAS NOT BEEN COMPLETED\n':
    exptn = 1
else:
    exptn = 0
```