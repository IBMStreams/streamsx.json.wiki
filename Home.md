# Welcome to the streamsx.json wiki!

For SPLDOC see [here](http://ibmstreams.github.io/streamsx.json)

## Operators
* [JSONToTuple](https://github.com/IBMStreams/streamsx.json/wiki/JSONToTuple-Operator)
* [TupleToJSON](https://github.com/IBMStreams/streamsx.json/wiki/TupleToJSON-Operator)

## Dependencies
This toolkit has been tested on Streams v3.2 or later.
There are no other dependencies.

## Compilation
To compile the toolkit, run `ant` in the toolkit directory.

## Utilities
### Type Helper
A helper utility to assist in creating SPL tuples from JSON strings.  

```streamsx.json/com.ibm.streamsx.json/scripts/createTypes.sh <json file>```  

This utility expects at least one JSON string in the file. It will print SPL types that closely match the JSON structure. 
Note that if there are any empty values in the JSON string, an UNKNOWN_TYPE type will be specified.
