A property is composed of a name, a domain or type, possible values and a comment and is specified as follows: 

```json
{
"..."
  "properties": [
    {
      "name": "<nameOfProperty>",
      "type": "<AvailablePropertyTypes>",
      "comment": "<commentOfProperty>",
      "possibleValues": "<AvailablePossibleValues>"
    }
  ]
"..."
}

```

Available property types or domains are: 
* String
* Integer
* Boolean

Available possible values are: 
```
Simple: "<value>"
List: <value>,<value>,<value>
Range: <minValue>..<maxValue> 
```
You can find examples below

* String List
```json
{
"..."
  "properties": [
    {
      "name": "Type",
      "type": "String",
      "comment": "type options",
      "possibleValues": "And,Or,Xor,Range"
    }
  ]
"..."
}
```
* Integer List

```json
{
"..."
  "properties": [
    {
      "name": "Cores",
      "type": "Integer",
      "comment": "Core options",
      "possibleValues": "1,2,3,4,5,6,7,8,9"
    }
  ]
"..."
}
```
* Range (min and max value)
```json
{
"..."
  "properties": [
    {
      "name": "Cores",
      "type": "Integer",
      "comment": "Core range",
      "possibleValues": "1..9"
    }
  ]
"..."
}
```