To load an anvil world, make a new entry in `atlas/atlas.json` (Should be created during startup.) Add a unique name, and add a key value pair as so:

`"loader": "ANVIL"`

This defines the loader to be used. Create a new folder as `atlas/{name}` and put all your `.mca` files in there.