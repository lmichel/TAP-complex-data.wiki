# Javascript API specifications

## General rules
- In any cases, all functions return a JSON with a field named `status` which value is set as `ok` in case of success. The rest of the messages is specific to each service. 
- In case of failure returned messages are like `{status:failed_or_other_status, message: "..."}`. The `message` content is case-specific.
- Table names can be given as qualified names (schema.table) or not (table)
- Table names are never returned as qualified names (schema.table) but always as simple table names
- The column descriptors (namely `Attribute_Handler`) always have the same structure `{name, db_name, type, ucd, utype, description, range}`
  - Field description:
    - `name`: Orginal name of the field
    - `db_name`: Field name as known by the DB.  Must be used to set constraints
    - `type`: data abse type of the attribute (string, int...) 
    - `ucd`: Unified Content Descriptor
    - `utype`: Model binding
    - `descriptor`: Text descriptor
    - `range`: Range of supported values: `{min, max}` or `[val1, val2...]`
  - Only `db_name` and `type` have always to be set.
  - If no name is given `name` takes the `dn_name` value.
  - All fields must be in the response, even the not set ones.
  - `Attribute_Handler` are managed by a specific JS class.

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
  - Failure: `{status:failed, message: "..."}`

## Disconnect a TAP service
- **Method**: 
  - `disconnect`
- **Action**:
  - Disconnect the TAP service
  - Reset all stored data
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: `{status: ok}`
  - Failure: `{status:failed, message: "..."}`

## TAP service getter
- **Method**: 
  - `getConnector`
- **Action**:
  - Returns the connection parameters
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: Dict with the following keys `{status: ok , service: {tapservice, schema, table}}`
    The table does not include the schema name.
  - Failure: `{status:failed, message: "No active TAP connection}`

## JSON object map getter
- **Method**: 
  - `getObjectMap`
- **Action**:
  - Returns the JSON map of the current connection
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: `{status: ok , object_map: {object map}}`
  - Failure: `{status:failed, message: "No active TAP connection"}`

## JSON joined table getter
- **Method**: 
  - `getJoinedTables`
- **Params**: 
  - `baseTable` (string): Table from which joint table are searched  
- **Action**:
  - Returns the list of the tables joined with `table`
    If `table` is undefined, the root table is taken as base table.
- **Return**: A dictionary with the searched tables.
  All table names are returned as simple name (without the schema name)
  - Succes: `{status: ok , base_table: baseTable joined_tables: [table1, .....]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Wrong table: `{status:failed, message: "table 'baseTable' is not part of the object map"}`

## ADQL query getter
- **Method**: 
  - `getRootQuery`
- **Params**: 
  - None
- **Action**:
  - Returns the ADQL query returning all the ids of the root table filtered by all constraints put on joined tables at any levels
- **Return**: A dictionary with the searched tables.
  All table names are returned as simple names (without the schema name)
  - Succes: `{status: ok, query: query}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message:"table 'baseTable' is not part of the object map"}`

## ADQL query runner
- **Method**: 
  - `getRunRootQuery`
- **Params**: 
  - None
- **Action**:
  - Runs the ADQL query returning all the ids of the root table filtered by all constraints put on joined tables at any levels.
    This method uses the async/await pattern to be synchrone like.
- **Return**: A status with the number of records found.
  - Succes: `{status: ok, result_size: size}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: query error message}`

## ADQL query ids getter
- **Method**: 
  - `getRootQueryIds`
- **Params**: 
  - None
- **Action**:
  - Returns the ids returned  by the ADQL query on the root table filtered by all constraints put on joined tables at any levels.
- **Return**: A status with the id list.
  - Succes: `{status: ok, root_ids: [id1, id2...]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Root field getter
- **Method**: 
  - `getRootFields`
- **Params**: 
  - None
- **Action**:
  - Returns all fields of root table rows returned  by the ADQL query on the root table filtered by all constraints put on joined tables at any levels.
- **Return**: A status with a list of field value arrays.
  - Succes: `{status: ok, field_values: [[field1, field2...],[field1, field2...]..]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Joined table ids getter
- **Method**: 
  - `getTableQueryIds`
- **Params**: 
  - `table`: string   
  - `join_key`: any: join key value
- **Action**:
  - Returns the ids returned  by the ADQL query on `table` filtered by all constraints put on joint tables at any levels.
- **Return**: A status with an id list.
  - Succes: `{status: ok, root_ids: [id1, id2...]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Table field getter
- **Method**: 
  - `getTableFields`
- **Params**: 
  - `table`: string 
  - `join_key`: any: join key value
- **Action**:
  - Returns all fields of the table rows returned  by the ADQL query on `table` filtered by all constraints put on joint tables at any levels.
- **Return**: A status with a list of field value arrays.
  - Succes: `{status: ok, field_values: [[field1, field2...],[field1, field2...]..]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Attribute handler getter
- **Method**: 
  - `getTableAttributeHandlers`
- **Params**: 
  - `table`: string 
- **Action**:
  - Returns the `table` attribute handlers.
- **Return**: A status with a list of AttributeHandlers.
  - Succes: `{status: ok, attribute_handlers: [{AH1, {AH2}...]}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Constraint setter
- **Method**: 
  - `setTableConstraint`
- **Params**: 
  - `table`: string : table on which the constraint is set (root table if undefined)  
  - `constraint`: string : ADQ constraint (to be put after a WHERE: no aggregation)
- **Action**:
  - Writes the constraint at he right place in the object map.
- **Return**: the operation status.
  - Succes: `{status: ok}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## Constraint reset
- **Method**: 
  - `resetTableConstraint`
- **Params**: 
  - `table`: string : table on which the constraint is reset (root table if undefined)  
- **Action**:
  - Removes the `table` constraints from the object map.
- **Return**: the operation status.
  - Succes: `{status: ok}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`

## All constraint reset
- **Method**: 
  - `resetAllTableConstraint`
- **Params**: None
- **Action**:
  - Removes all constraints on the object map.
- **Return**: the operation status.
  - Succes: `{status: ok}`
  - Failure: 
    - Not connected: `{status:failed, message: "No active TAP connection"}`
    - Other error: `{status:failed, message: error_message}`
