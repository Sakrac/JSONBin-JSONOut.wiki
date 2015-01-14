#JSONOut

##Summary
- **JSONOut** (struct) is used to maintain an output to a json file
- Keeps a small memory buffer and writes that to the file as it fills up.
- No internal allocations (except what the file system might do)

##Usage
- First create a **jout::JSONOut** structure to pass around; **new JSONOut** or simply create on stack (requires a bit over than 4 kb). You'll need to pass in a FILE pointer, either in the constructor or by calling **set_file()**.
- Call '**push(name, value)**' or '**element(value)**' functions to add values. Push functions take a name and a value, element functions requires an array and only takes values.
- '**element()**' usage can be replaced with '**push(name)**', 'element' functions are provided to distinguish code writing arrays and code writing objects. The name argument passed in to **push()** will just be ignored.
- To add an object, call **push_object(name)** or **element_object()** if creating an object within an array.
- To add an array, call **push_array(name)** or **element_array()** if creating an array within an array.
- To close an object or an array call **scope_end()**, or **close_array()**/**close_object()**.
- To complete the JSON output call **finish()** and then close your file.
- If an error occurs push/element function will return false and nothing further will be added to the file. It is safe to check for errors only occasionally or at the end. Call **last_error()** to get an error code (**JSONOut::JSONOutError**)

##Optional compiled traits
Near the top of jsonout.h, comment in/out defines or specify as precompiled flags:

	#define JO_SUPPORT_WCHAR
	#define JO_FAST_FRAC
	#define JO_ALLOW_ROOT_ARRAY
- **JO_SUPPORT_WCHAR**: Enable wchar_t as arguments to **push()**/**element()** functions
- **JO_FAST_FRAC**: Since snprintf can be really slow with a massive amount, so enabling this makes JSONOut use an internal floating point to string function (default). This can be disabled.
- **JO_ALLOW_ROOT_ARRAY**: Allows exporting a JSON file that is an array, meaning that the first character can be '[' instead of '{'. To export a JSON root array file pass this in as a constructor to JSONOut or call set_rootArray before adding any items. Note that this is not valid JSON file data but is a feature of some parsers.

##Notes
- Users changing code to fit a purpose is encouraged over supplying a solution containing every possible suggestion and lots of bugs.
- If standard file IO isn't desired it is trivial to modify the only function doing file access: **JSONOut::write_buf()**.
