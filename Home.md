# CommonParser

## Intoduction
Think about content of network packet as set of blocks of fields.
Each block has a name and contains some fields.
Each fields has a name, a type and other properties.

Look at this code
``` lua
PacketBlock.new(		"EX02_MOVE_FORWARD"	)
	:add( PacketField.new(	"distance",	ftypes.INT16 ) )
	:add( PacketField.new(	"le_field",	ftypes.INT16, nil, xend.LE ) )
	:register_dissector()
```
Block `EX02_MOVE_FORWARD` is described here. It contains two fields `distance` and `le_field`. Each field has two byte length but `le_field` has little-endian order of representation.