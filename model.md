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
            "target": "oidref"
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