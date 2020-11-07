## Dummy Example

### Basic Example: 2 tables 

Let's consider the following schema:
```
table1(key1) joint with table2(key2)
```

#### Message returned getObjectMap

```json
{
  "succes": {
    "status": "OK",
    "object_map": {
      "table2": {
        "schema": "public",
        "description": "",
        "join_tables": {
          "table1": {
            "schema": "public",
            "columns": [],
            "constraints": "",
            "from": "key1",
            "target": "key2"
          }
        }
      }
    }
  }
}
```