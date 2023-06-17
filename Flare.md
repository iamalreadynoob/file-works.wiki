# Conctructor

**Parameter(s)**: Dimension _dimension_, String _path_

***

# getDimension

**Parameter(s)**: void

**Returns**: Dimension

***

# launch

**Parameter(s)**: void

**Returns**: void

***

# getBrick

**Parameter(s)**: ArrayList\<Integer\> _location_ / String _location_

**Returns**: String

* **location** values must include 0 or higher than Integer numbers. If location will be written by using String, using square brackets or not, both of them are allowed. 

***

# setBrick

**Parameter(s)**: ArrayList\<Integer\> _location_ / String _location_ , String value

**Returns**: void

* **location** values must include 0 or higher than Integer numbers. If location will be written by using String, using square brackets or not, both of them are allowed. 

***

# save

**Parameter(s)**: void

**Returns**: void

* It saves changes on the file.

***

# getColumn

**Parameter(s)**: String _pattern_

**Returns**: ArrayList\<String\>

* The pattern must be written **location form** without brackets. Additionally, there must be integer only one position coordinate, rest of must be written as 'x' letter. 

***

# getColumnWithPos

**Parameter(s)**: String _pattern_

**Returns**: Map\<String, String\>


* The pattern must be written **location form** without brackets. Additionally, there must be integer only one position coordinate, rest of must be written as 'x' letter. 

***

# filter

**Parameter(s)**: String pattern

**Returns**: ArrayList\<String\>

* The pattern must be written **location form** without brackets. Additionally, positions except from requested layers must be written as 'x' letter. 