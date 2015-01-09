Welcome to the JSONBin / JSONOut wiki!

For an easy to read JSON specification, visit <http://json.org>. While the JSON format is trivial to read there are some details that may help clarify issues.

This repository consists of two parts, JSONBin to parse JSON files and JSONOut to generate JSON files. The two parts work separately with no shared information.

JSONBin is a function call which takes a text file loaded into memory and returns a single memory block with the contents parsed into a single array that preserves the tree structure. [[Detailed JSONBin Usage|JSONBin Usage]].

JSONOut is a C++ class with member functions for adding objects, arrays, name/value pairs and array elements. It tracks what is being added to properly format the JSON file.

The C++ files in the Samples folder are meant to illustrate the usage of JSONBin and JSONOut in different ways.
***