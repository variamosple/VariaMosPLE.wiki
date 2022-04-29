The available restrictions are: 

* **Unique name**, this restriction is composed of a set of element names and is specified as follows.

```json
{
  "restrictions": {
    "unique_name": {
      "elements": [["<nameOfElement>"]]
    }
  }
}
```

Examples: 

if you need to assign the unique name restriction to several elements

```json
{
  "restrictions": {
    "unique_name": {
      "elements": [["Root"], ["Bundle"]]
    }
  }
}
```

if you need to assign the unique name restriction to a set of elements

```json
{
  "restrictions": {
    "unique_name": {
      "elements": [["Component", "Fragment"], ["File"]]
    }
  }
}
```


* **Quantity of elements**, this restriction is composed of an element name, minimum value and maximum value. This restriction is specified in the following way

```json
{
  "restrictions": {
    "quantity_element": [
      {
        "element": "<nameOfElement>",
        "min": "<minValue>",
        "max": "<maxValue>"
      }
    ]
  }
}
```

Example: 


```json
{
  "restrictions": {
    "quantity_element": [
      {
        "element": "Root",
        "min": 1,
        "max": 1
      }
    ]
  }
}
```

if you need assign more than one element
```json
{
  "restrictions": {
    "quantity_element": [
      {
        "element": "Root",
        "min": 1,
        "max": 1
      },
      {
        "element": "Fragment",
        "min": 0,
        "max": 9999
      }
    ]
  }
}
```

If you need to create more restrictions, you can read [this guide](https://github.com/mauroagudeloz/VariaMosPLE/wiki/Create-Restrictions)