# CommonParser

## Intoduction
Think about content of network packet as set of blocks of fields.
Each block has a name and contains some fields.
Each field has a name, a type and other properties.

Look at this code
``` lua
PacketBlock.new(            "SIMPLE_BLOCK"	)
    :add( PacketField.new(  "distance", ftypes.INT16 ) )
    :add( PacketField.new(  "le_field", ftypes.INT16, nil, xend.LE ) )
    :register_dissector()
```
Block `SIMPLE_BLOCK` is described here. It contains two fields `distance` and `le_field`. Each field has two byte length but `le_field` has little-endian order of representation.

The presence of field or block in a packet may depend on the value of a other field. You can also use array of fields or blocks.

Besides describing the set of blocks, you need to define the protocol itself and its dissector
``` lua
do
    local proto_name        = "ex01"
    local proto_long_name   = "Example-01 Protocol"
    local proto_col_name    = "Example01"

    my_proto = Proto( proto_name, proto_long_name )

    function my_proto.dissector( buffer, pinfo, tree )
        pinfo.cols.protocol = proto_col_name
        local subtree   = tree:add( my_proto, buffer() )
        local block     = PacketBlock.get( "SIMPLE_BLOCK" )

        block:dissect( buffer(0):tvb(), pinfo, subtree )
    end

end
```
And maps protocol to desirable port
``` lua
tcp_table = DissectorTable.get( "tcp.port" ) 
tcp_table:add( 34500, my_proto )
```

## See also

* [Examples](https://github.com/Sergey-Zorin/CommonParser/wiki/Examples)
* [Detailed discription](https://github.com/Sergey-Zorin/CommonParser/wiki/Examples)
