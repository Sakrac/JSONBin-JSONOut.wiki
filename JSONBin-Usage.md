###Summary
- "**Item**" is used as a collective term to describe each json name/value, object, array and array element
- Input: JSON text file (already in memory, utf-8 or ansi assumed) and its size
- Return: Pointer to an array of **JBItem**

##Preferences
JSONBin can be configured by defining or commenting out the following labels near the top of JSONBin.h
(Preferably these would be precompile settings such as .vsprops).

	//#define JB_INLINE_STRINGS
	#define JB_KEY_HASH(hash, x) (((x) ^ hash) * JB_FNV1A_PRIME)
	#define JB_KEY_HASH_AND_NAME
	//#define JB_64BIT_VALUES
	//#define JB_STRLEN
	//#define JB_WCHAR16
	#define JB_UTF16_SURROGATE_PAIRS
	#define JB_HASH_COUNT_DIV 4
	#define JB_HANDLE_UTF8_BOM
	#define JB_ALLOW_ROOT_ARRAY
	#define JB_ALLOW_C_COMMENTS

- **JB_INLINE_STRINGS**: direct pointers to strings; Easier debugging but breaks ability to relocate returned data or save/reload binary data.
- **JB_KEY_HASH**: hashed keys; Store keys as hashed values. Define is also hash function. Useful with findByHash method to find a JBItem.
- **JB_KEY_HASH_AND_VALUE**: both hashed keys and string keys; Keep both the key string AND key hash.
- **JB_64BIT_VALUES**: 64 bit values; Converted numbers are stored as 64 bit, recommended for cases where values are read and then saved even if 32 bits are only necessary.
- **JB_WCHAR16**: wchar_t support; Store strings in memory as wchar_t and assume that this means utf-16 (Windows makes this assumption). Makes it easier to work with Windows but a range of codes are not valid to store.
- **JB_UTF16_SURROGATE_PAIRS**: utf-16 pairs; Non-standard but not really a good case for not supporting. Allows adding pairs of utf-16 characters using \ud800+high 10 bits, \udc00+low 10 bits for higher value utf-16 characters.
- **JB_HASH_COUNT_DIV**: size of hash table; This just controls the size of the hash table for deduplication of strings, if this number is smaller the hash table uses more memory but might be faster.
- **JB_HANDLE_UTF8_BOM**: skip bom if detected; Typically it seems JSON files omits the utf-8 bom, but since it is an error if the first character of a JSON file isn't '{' this is a trivial and safe addition.
- **JB_ALLOW_ROOT_ARRAY**: some JSON files may begin with '[' instead of '{' indicating that the entire file is a JSON array. This trait handles that and if detected changes the root JBItem to JB_ARRAY instead of JB_ROOT. If this trait is disabled this type of file will return an error on parsing (JBERR_UNEXPECTED_BRACKET).
- **JB_ALLOW_C_COMMENTS**: If "//" or "/\*" is encountered outside of strings, skip comment section (to end of line or until "\*/" is found). This does not conform to the JSON format but it doesn't break it to allow. Added because in [Google's JSON StyleGuide](https://google-styleguide.googlecode.com/svn/trunk/jsoncstyleguide.xml) the examples clearly have comments in them (the top of the page claims that these should be ignored and are just clarifications on the examples and is not to be included, but then why are those comments looking so useful?)

##Usage
- Call JSONBin with a JSON text file in memory
- Check parsing stats with optional JBRet structure
- Iterate over an array of fixed size items to process data (tree structure intact)
- Single call to free() to clean up.
- JBItem member functions
	- **getType()**: Get item type (JB_OBJECT, JB_STRING, etc. See JBType enum)
	- **getHash()**: Get the hashed value of the item name (user defined or fnv1a)
	- **getName()**: Get the name as a string (if included, otherwise a string of the hash)
	- **getNameLen()**: Get the number of chars/wchars for the name
	- **getStr()**: Get the string value of the item (requires type JB_STRING)
	- **getStrLen()**: Get the length of the string value of the item
	- **getInt()**: Get the integer value of the item (requires type JB_INT or JB_FLOAT)
	- **getFloat()**: Get the float value of the item (requires type JB_INT or JB_FLOAT)
	- **getBool()**: Get the bool value of the item (requires type JB_BOOL)
	- **getChild()**: Get the first child item (requires type JB_OBJECT or JB_ARRAY)
	- **getSibling()**: Get the next item at this level (returns 0 after last)
	- **getChildCount()**: Get the number of child items (requires type JB_OBJECT or JB_ARRAY)
	- **size()**: same function as getChildCount()
	- **end()**: returns terminating JBIterator (NULL pointer)
	- **begin()**: returns a JBIterator of getChild()
	- **findByHash(**hash**)**: returns a child item of this item with a name that is hashed to this value

- **JBIterator usage** (optional method of parsing, more STL-like)
	- **++**JBIterator: step to next item at current hierarchy level
	- **successor()**: return next item at current hierarchy level
	- **has_successor()**: check if there is a successor
	- */->: return pointer to JBItem referenced by JBIterator
	- **==**/**!=**: compare if two iterators point to same JBItem
	- **bool()**: check if JBIterator has a valid reference to a JBItem

##Typical Operation
    {
        // pRoot is the root object, it will have children
        JBItem *pRoot = JSONBin(...);
        
        // Go through all the objects and array on the root of this JSON file
        for (JBItem *pChild = pRoot->getChild(); pChild; pChild = pChild->getSibling()) {
            // do something based on the hash of the name of the child item
            switch (pChild->getHash()) {
                case FNV1A_id:
                    ProcessIdItem(pChild);
                    break;
                ...
            }
        }
    }


###Detail of operation

Read in a text JSON file and return a binary interpretation with the following traits:
- single allocation (clean up all memory with a single call to free with the returned pointer)
- in order to speed up string de-duplication, a string cache is allocated temporarily and potentially a lookup table for converted strings.
- if parsing returned data depth first always traverse memory linearly
- unique strings similarly traverse memory linearly, duplicate strings are shared.
- if relocating memory no fixup required (binary can be saved to disk and reloaded without re-processing or fixup).
- it should be possible to re-generate a valid same ordered JSON text file from binary data unless string keys were not stored. Floating point values will only retain as much precision as the system allows. Also all text codes will be converted to utf-8.

###Notes
- result data size may be larger than text data size
- parser is fairly strict about input and will exit at the first issue but is not explicitly strict
- string locale can conflict with JSON style so parsing is strictly utf-8 JSON
- editing code locally to fit specific needs is encouraged rather than globally supporting every possible condition.