### JSON Map of a Table Hierarchy

The json map has 3 blocks:
* `root_table`: gives the location of the root table
* `table`: flat list of all the tables contained in the hierarchy. This flat list allows a direct acces to table descriptions without browsing the hierarchy.
  * The ADQL constraints are put here 
  * The attribute handlers are stored here on demand (`getAttributeHandler` method)
  * This block is used as a cache for the attribute handlers
* `map`: table hierarchy with join rules.


```json
{
  "root_table" :{
      "name": "root_table_name",
      "schema": "schema"
  },
  "tables":{
     "table1" :{
       "description": "...",       
       "column": [],
       "constraints": ""
     },
     "table2" :{
       "description": "...",       
       "column": [],
       "constraints": ""
     },
     "table11" :{
       "description": "...",       
       "column": [],
       "constraints": ""
     },
     ...
   },
  "map": {
    "root_table_name":{
       "join_tables": {
          "table1": {
            "from": "oid",
            "target": "oidref",
            "join_tables": {
               "table11": {
                 "from": "key1",
                 "target": "key11",
                 "join_tables": {}
                 }
            },
            "table2": {
              "from": "key1",
              "target": "key2",
              "join_tables": {}
             }, 
           ...
  }
}
```