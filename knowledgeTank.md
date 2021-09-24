## semanticTank internal description
 All of the return format of the methods of this object follow the usual format `{"status":true|false,"error?":{}}` the fields described under the return section are added to the base object in case of success.
### internal objects:

#### UCD storage
```JSON
{
    "name":["meta.id","meta.main", "meta.id"],
    "longitude": ["pos.eq.ra;meta.main", "pos.gal.lon;meta.main","pos.eq.ra", "pos.gal.lon"],
    "latitude": ["pos.eq.dec;meta.main", "pos.gal.lat;meta.main","pos.eq.dec", "pos.gal.lat"],
    "luminosity": ["..."]
}
```
#### Tap services descriptor storage
```JSON
{
    "shortname":{
        "tapService":"url to the tap service",
        "scheme":"scheme to explore",
        "table":"a root table"
    }
} 
```
#### Preset value storage
```JSON
{
    "table.column":{
        "available_values": ["sets of commun value to propose"],
        "default_value": "a common value to propose as a default"
    }
}
```
### methods

#### processAH
 - params : 
   - AHList:Array; list of attribute handlers
 - return : 
   - AHList:Array; list of the same attribute handlers but with their `default_value` and `available_value` attribute set
   - selectedAH:Array; list of attribute handlers selected to be default possible value of interest for the user may be empty

#### getDescriptors
 - return : 
   - descriptors:Object; the descriptor storage object.
