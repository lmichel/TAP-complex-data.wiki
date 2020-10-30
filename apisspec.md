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

## JSON. map getter
- **Method**: 
  - `getServiveMap`
- **Action**:
  - Returns the JSON map of the current connection
- **Params**: None
- **Return**: A dictionary with the action status.
  - Succes: JSON map
  - Failure: `{status:failed, message ("No active TAP connection")}`