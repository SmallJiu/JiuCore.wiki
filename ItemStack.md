item have 5 method to add:

// NBT's '"' need use '\\\"',

// looks like \\\"key\\\": \\\"any value\\\",

// and dont not use line feed

1. "name@count@meta@nbt"

> "minecraft:stone@2@10@{\\\"str\":\\\"Hi_This_Is_Item\\\"}"

***

// the item will not hava nbt

// looks like 'name@count@meta@{}'

2. "name@count@meta"

> "minecraft:stone@2@10"

***

// the item with use 'meta 0'

// looks like 'name@count@0'

3. "name@count"

> "minecraft:stone@2"

***

// the item with use '1 count' and 'meta 0'

// looks like 'name@1@0'

4. "name"

> "minecraft:stone"

***

5. JsonObject
```
{
  "name": "minecraft:stone",// the item name, must need
  "count": 4,// the item count/amount, if not fount, wiil use 1 to set item count
  "meta": 5,// the item nbtTags, if not fount, wiil use 0 to set item meta
  "nbt":{
    "boolean":{
       "key": false
     },
     "string":{
      "key": "value" 
    },
    "long":{
      "key":value
    },
    "int":{
      "key":value
    },
    "float":{
      "key":value
    },
    "double":{
      "key":value
    },
    "byte":{
      "key":value
    },
    "short":{
      "key":value
    },
    "int_array":{
      "key": [321,9345,6165]
    },
    "byte_array":{
      "key": [1,3,4]
    },
    "tags":{
      "key":{
        // some tags...
      }
    }
  }
}
```