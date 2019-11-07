`getClosest` can be a tricky method because it returns a unique and unexpected data type. Additionally, there are situations where using the object accessed by this method to, say, define a region will fail. This is despite the fact that accessing this object via `getClosest` appears to be indistinguishable from the same object accessed by other techniques.

## Accessing the closest object
You probably want to select one or more of the objects returned in the dictionary for region assignment, or something similar; you may have found that you are unable to access it directly from the dictionary, though. The workaround is to use the coordinates for the object returned in the dictionary with a `findAt` method.

Example:

`>>> g = v.getClosest(coordinates=((0.25, 0.33, 0.0), ))`

`>>> coords = g[0][1]  # this assigns the tuple of coordinates for the actual location of the object`

`>>> vert = v.findAt((coords, ))  # this returns the object at coords in a way that we can use without failure`

`>>> vert`

`mdb.Models['myModel'].parts['myPart'].vertices[25]`

`>>> myRegion = mdb.Models['myModel'].rootAssembly.Set(name='mySetName', vertices=vert)`

## Details on use
getClosest requires the `coordinates` argument, taking a sequence of spacial coordinates (which are 3-tuples, for each) and returns a Python dictionary. This dictionary has as its keys the integers 0 through n-1 where n is the number of coordinates provided to getClosest. The values of the dictionary are tuples, the first element of which is the nearest object to the associated coordinate (where the type of the object is a geometry or similar depending on what we are applying getClosest to). The second element of the dictionary value tuple is the **actual** coordinates of this object.

Here's an example for a vertex array `v`:

`>>> g = v.getClosest(coordinates=((0.25, 0.33, 0.0), (0.57, 1.6, 0.81)))  # this is a request to find the closest vertices to the points (0.25, 0.33, 0.0) and (0.57, 1.6, 0.81)`

`>>> g.keys()`

`[0, 1]  # these are the keys to the dictionary g. 0 corresponds to the object found closest to (0.25, 0.33, 0.0), 1 is the key for the object closest to (0.57, 1.6, 0.81)`

`>>> g[0]  # access the value of the dictionary corresponding to key 0`

`(mdb.Models['myModel'].parts['myPart'].vertices[25], (0.24, 0.38, 0.02))  # a tuple containing the vertex object found near (0.25, 0.33, 0.0) and the actual coordinates of that object`