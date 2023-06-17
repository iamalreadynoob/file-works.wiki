## Explaination

* Simple cluster files store two clusters inside file with their **relationships**.
* These relationships are **combination**, **intersection**, **difference** and **xor**.
* These files have **sclu** extension.

***

## Pattern

```
NAME=Set-1,Set-2
Set-1 AS A
Set-2 AS B
@A
one item for each line
ENDSET
@B
one item for each line
ENDSET
@A^B
one item for each line
ENDSET
@AvB
one item for each line
ENDSET
@A-B
one item for each line
ENDSET
@B-A
one item for each line
ENDSET
@A_xor_B
one item for each line
ENDSET
```

***

## Example

```
NAME=groupA,groupB
groupA AS A
groupB AS B
@A
Germany
Algeria
Switzerland
ENDSET
@B
Netherlands
Libya
Switzerland
ENDSET
@A^B
Switzerland
ENDSET
@AvB
Germany
Algeria
Switzerland
Netherlands
Libya
ENDSET
@A-B
Germany
Algeria
ENDSET
@B-A
Netherlands
Libya
ENDSET
@A_xor_B
Germany
Algeria
Netherlands
Libya
ENDSET
```