# setNeutralizer

**Parameter(s)**: char _neutralizer_

**Returns**: void

***

# setSeparator

**Parameter(s)**: char _separator_

**Returns**: void

***

# setDefault

**Parameter(s)**: void

**Returns**: void

***

# write

**Parameter(s)**: String _path_, ArrayList\<ArrayList\<String\>\> _columns_

**Returns**: void

* Columns must have the ArrayList\<String\> of headers in index 0. Then, every single column inside it should be ordered according to headers.

***

# append

**Parameter(s)**: String _path_, ArrayList\<String\> _lines_

**Returns**: void

***

# change

**Parameter(s)**: String _path_, String _column_, int _index_, String _newData_

**Returns**: void 

***

# delete

**Parameter(s)**: String _path_, int _index_

**Returns**: void

***

# addColumn

**Parameter(s)**: String _path_, String _header_, ArrayList\<String\> _column_

**Returns**: void

***

# deleteColumn

**Parameter(s)**: String _path_, String _header_

**Returns**: void