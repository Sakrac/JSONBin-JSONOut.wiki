#JSONBin / JSONOut wiki!

For an easy to read JSON specification, visit <http://json.org>. While the JSON format is trivial to read there are some details that may help clarify issues.

This repository consists of two parts, JSONBin to parse JSON files and JSONOut to generate JSON files. The two parts work separately with no shared information.

##JSONBin

JSONBin is a function call which takes a text file loaded into memory and returns a single memory block with the contents parsed into a single array that preserves the tree structure.

JSONBin is namespaced with jbin.

[[Detailed JSONBin Usage|JSONBin Usage]].

##JSONOut

JSONOut is a C++ class with member functions for adding objects, arrays, name/value pairs and array elements. It tracks what is being added to properly format the JSON file.

JSONOut is namespaced with jout.

[[Detailed JSONOut Usage|JSONOut Usage]].

##Samples

There are a variety of sample code included with a visual studio 2013 solution and an xcode workspace to simplify browsing.

###Sample_Resave
This sample will load a JSON file (first command line argument), iterate over all items in the tree and save out a reformatted JSON file (second command line argument or replacing the .json extension with .rsv.json). This shows how to go through all items in a JSONBin array and send the same data to JSONOut.

###Sample_SceneGraph
This sample will generate a typical game level layout file randomly (lazy naming, too much of everything), save this as "scene.json" and then reload that JSON file. This shows one possible way to implement load and save for JSON data, and can also generate huge JSON files with a little bit of everything. This also shows how JBIterator works.

###Sample_Numbers
This sample is more of a test, it shows numeric precision based on values passed in. It generates a file named numbers.json that can be inspected in any text editor.

###Sample_BehaviorTree
This sample relates to the problem of code and data syncing, where the data layout can change independently of the code structures. This sample preprocesses a type json file with a layout json file to generate something that can rearrange the binary data when loaded. This sample isn't very specific to JSON parsing but it is an interesting problem.

***