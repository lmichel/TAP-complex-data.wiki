# Javascript API specifications

## Connect a TAP service
- **Method**: 
  - `connect`
- **Action**:
  - Connect the TAP service
  - Get all meta data requested to build the JSON map
  - Build the JSON map
- **Params**: Dict with the following keys `{tapservice, schema, table}`
  - `tapservice` (string): URL of the TAP service
  - `schema` (string): Schema containing the complex object  
  - `table` (string): Root table of the complex object  
- **Return**: A dictionary with the action status.
  - Succes: `{status: ok}`
  - Failure: `{status:failed, message ("...")}`

## TAP service getter
- **Method**: 
  - `getConnector`
- **Action**:
  - Returns the connection parameters
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: Dict with the following keys `{tapservice, schema, table}`
  - Failure: `{status:failed, message ("No active TAP connection")}`

## JSON object map getter
- **Method**: 
  - `getObjectMap`
- **Action**:
  - Returns the JSON map of the current connection
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: JSON map
  - Failure: `{status:failed, message ("No active TAP connection")}`

## JSON joint table getter
- **Method**: 
  - `getJointTables`
- **Params**: 
  - `baseTable` (string): Table from which joint table are searched  
- **Action**:
  - Returns the list of the tables joint with `table`
    If `table` is undefined, the root table is taken as base table.
- **Return**: A dictionary with the searched tables.
  All table names are returned as simple name (without the schema name)
  - Succes: `{base_table: baseTable: [table1, .....]}`
  - Failure: 
    - Not connected: `{status:failed, message ("No active TAP connection")}`
    - Wrong table: `{status:failed, message ("table 'baseTable' is not part of the object map")}`
