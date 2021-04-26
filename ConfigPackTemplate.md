# ConfigPackTemplate

## id
* Type: [String](./String)    

The ID of the config pack.


## noise
* Type: [Map](./Map)\<[String](./String), [NoiseSeeded](./NoiseSeeded)\>    

Noise functions to be made available
to noise equations in the config pack.

Keys are Paralithic function IDs,
values are noise functions.


## addons
* Default value: addons = new HashSet<>()    
* Type: [Set](./Set)\<[TerraAddon](./TerraAddon)\>    

Addons this pack depends on.


## variables
* Default value: variables = new HashMap<>()    
* Type: [Map](./Map)\<[String](./String), [Double](./Double)\>    

Variables to be made available
to noise equations in the config pack.

Keys are variable IDs,
values are variable values.


## beta.carving
* Default value: betaCarvers = false    
* Type: [Boolean](./Boolean)    

Whether to enable beta noise
carvers.


## functions
* Default value: functions = new LinkedHashMap<>()    
* Type: [LinkedHashMap](./LinkedHashMap)\<[String](./String), [FunctionTemplate](./FunctionTemplate)\>    



## structures.locatable
* Default value: locatable = new HashMap<>()    
* Type: [Map](./Map)\<[String](./String), [String](./String)\>    



## blend.terrain.elevation
* Default value: elevationBlend = 4    
* Type: [Integer](./Integer)    



## vanilla.mobs
* Default value: vanillaMobs = true    
* Type: [Boolean](./Boolean)    



## vanilla.caves
* Default value: vanillaCaves = false    
* Type: [Boolean](./Boolean)    



## vanilla.decorations
* Default value: vanillaDecorations = false    
* Type: [Boolean](./Boolean)    



## vanilla.structures
* Default value: vanillaStructures = false    
* Type: [Boolean](./Boolean)    



## author
* Default value: author = "Anon Y. Mous"    
* Type: [String](./String)    



## disable.sapling
* Default value: disableSaplings = false    
* Type: [Boolean](./Boolean)    



## version
* Default value: version = "0.1.0"    
* Type: [String](./String)    



## disable.carvers
* Default value: disableCarvers = false    
* Type: [Boolean](./Boolean)    



## disable.structures
* Default value: disableStructures = false    
* Type: [Boolean](./Boolean)    



## disable.ores
* Default value: disableOres = false    
* Type: [Boolean](./Boolean)    



## disable.trees
* Default value: disableTrees = false    
* Type: [Boolean](./Boolean)    



## disable.flora
* Default value: disableFlora = false    
* Type: [Boolean](./Boolean)    



