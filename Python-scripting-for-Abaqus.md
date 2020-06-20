Abaqus ships with a Python interpreter and uses an extended form of the language as its scripting interface. Version details for Abaqus the research group is currently using are in the table below.

| Abaqus/CAE Version | Build ID | Python Version |
| --- | --- | --- |
| 2019 | 2018_09_24-12.41.51 157541 | 2.7.3 |

Unfortunately, as of this writing, the latest version of Abaqus uses Python 2.7.3 which is quickly being deprecated as more and more developers switch to the now mature Python 3 platform. This presents challenges to the research group as the likelihood increases that new students with Python experience may be unfamiliar with Python 2.7, and therefore it may not always behave as expected. Additionally, the Abaqus specific extensions to the language can be cryptic and, despite the extensive length of the official reference, documentation for specific operations are not always documented in a useful way for researchers.

## Useful links
These are useful external resources you my find useful while scripting Abaqus.
* [Abaqus Scripting Reference Guide](https://help.3ds.com/2019/english/DSSIMULIA_Established/SIMACAEKERRefMap/simaker-c-ov.htm?ContextScope=all&id=50ac8ffe28964b44ac6109674814fe26#Pg0): documents all the classes and methods available in the Abaqus extension to Python.
* [Abaqus Scripting User's Guide](https://help.3ds.com/2019/english/DSSIMULIA_Established/SIMACAECMDRefMap/simacmd-c-ov.htm?ContextScope=all&id=eceb8c7b548640e8986e7a86c8776f52#Pg0): an occasionally useful guide that walks users through the basics of Python, how to script Abaqus, the C++ API, and a few simple examples.
* [Python 2.7.17 documentation](https://docs.python.org/2/index.html): the official documentation for the latest version of Python 2.7, practically unchanged from 2.7.3 used in Abaqus.

## Abaqus scripting howtos
Howtos, created by research group members, that document how to overcome some of the more common challenges you may encounter while scripting Abaqus.
* [[getClosest]]
* [[Exception handling]]
* [[Odb duplicate set or surface]]
