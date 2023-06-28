# Classification

* Most of all defined Markdown components were collected inside three different enum classes: **Brick**, **Queue** and **Linkage**.

## Brick

**Brick** contains:

* BOLD
* EMOJI
* H1
* H2
* H3
* H4
* H5
* H6
* HIGHLIGHT
* ITALIC
* PLAIN
* STRIKETHROUGH
* QUOTE

## Queue

**Queue** contains:

* ORDERED_LIST
* TABLE
* TABLE_WITH_CSV
* TABLE_WITH_HEADERS_FIRST
* TASKLIST
* UNORDERED_LIST

## Linkage

* FOOTNOTE
* IMAGE
* LINK

***

# Methods

## open

**Parameter(s)**: String _path_, char _mode_

**Returns**: void

* This method opens the file, starts the process and determines the requested writing mode.

### Modes

* **w**: _write_. If the file is not empty it deletes everything and then writes.
* **a**: _append_. It appends the new text to the end of the old one.
* **t** _top_. It writes new text, then appends the old one.

## close

**Parameter(s)**: void

**Returns**: void

* By calling this function, the designed text is written on the file.

## write

**Parameter(s)**: Brick brick, String text

**Returns**: void

## writeln

**Parameter(s)**: Brick brick, String text

**Returns**: void

* Unlike _write_, _writeln_ function jumps to the **new line** after the text.

## addQueue

**Parameter(s)**: Queue queue, ArrayList\<String\>... inputs

**Parameter(s)**: Queue queue, ArrayList\<ArrayList\<String\>\> inputs

**Parameter(s)**: Queue queue, String path

**Returns**: void

### Tasklists

* If a tasklist component is desired to implement inside the text, there must be given two ArrayList\<String\> parameters. During first one holding task inputs, the second one holds complementing information about them.

* In the second ArrayList, the required data may be stored with vary representations:

| Task is done | Task is not done |
| --- | --- |
| 1 | 0 |
| true | false |
| t | f |
| yes | no |
| y | n |
| done | not |
| x | o |

* At the background, library is not sensitive to capital letters, which is why there is no importance the writing form of data.

### Tables

* If **TABLE** is selected type then each ArrayList\<String\> which holds a column must start with its header (index 0).
* If **TABLE\_WITH\_HEADERS\_FIRST** is selected type then first ArrayList\<String\> must hold all headers.

## addLinkage

**Parameter(s)**: Linkage linkage, String prompt, String link

**Returns**: void

## addCode

**Parameter(s)**: String lang, boolean isFenced, String code

**Parameter(s)**: String lang, boolean isFenced, ArrayList\<String\> codeLines

**Returns**: void

## drawLine

**Parameter(s)**: void

**Returns**: void