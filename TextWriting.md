* All methods are static.

***

# write

**Parameter(s)**: String _path_, ArrayList\<String\> / String[ ] _lines_ / String _line_

**Returns**: void

***

# append

**Parameter(s)**: String _path_, ArrayList\<String\> / String[ ] _lines_ / String _line_

**Returns**: void

***

# appendTo

**Parameter(s)**: String _path_, ArrayList\<String\> / String[ ] _lines_ / String _line_, int _before_

**Returns**: void

* Adds text inside text which already exists.

***

# change

**Parameter(s)**: String _path_, String _newLine_, int _line_

**Returns**: void

* It changes the requested line.

***

# changeAt

**Parameter(s)**: String _path_, String _changed_, int _line_, int _from_, int _to_

**Returns**: void

* It changes the requested string part with a new one inside the requested line. from and to values are inclusive.

***

# appendAt

**Parameter(s)**: String _path_, String _appended_, int _line_, int _after_, boolean _leftspace_, boolean _rightspace_

**Returns**: void

* It appends the requested string part inside the requested line after the requested index.

***

# delete

**Parameter(s)**: String _path_, int _line_

**Returns**: void

* It deletes the requested line.