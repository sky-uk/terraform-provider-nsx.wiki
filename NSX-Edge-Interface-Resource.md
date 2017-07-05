The EDGE_INTERFACE resource allows the creation and management of a list of edge
interfaces on a Distributed Logical Router (DLR).

#### Example Usage

```terra
resource "nsx_logical_switch" "virtual_wire1" {
    desc     = "Terraform managed Logical Switch"
    name     = "logical_switch1"
    tenantid = "tf_testid"
    scopeid  = "vdnscope-1"
}

resource "nsx_logical_switch" "virtual_wire2" {
    desc     = "Terraform managed Logical Switch"
    name     = "logical_switch1"
    tenantid = "tf_testid"
    scopeid  = "vdnscope-1"
}

resource "nsx_edge_interface" "edge_interface" {
    edgeid = "edge-50"
    edgeinterfaces = [
        {
            "name" = "edge_interface1"
            "isconnected" = true
            "connectedtoid" = "${nsx_logical_switch.virtual_wire1.id}"
            "interfacetype" = "internal"
            "mtu" = 1500
            "addressgroups" = [
                {
                    "primaryaddress" = "10.152.162.1"
                    "subnetmask"     = "255.255.255.0"
                },
            ]
        },
        {
            "name" = "edge_interface2"
            "isconnected" = true
            "connectedtoid" = "${nsx_logical_switch.virtual_wire2.id}"
            "interfacetype" = "internal"
            "mtu" = 1500
            "addressgroups" = [
                {
                    "primaryaddress" = "20.152.162.1"
                    "subnetmask"     = "255.255.255.0"
                },
            ]
        },
    ]
}
```

#### Argument Reference

The following arguments are supported:
 
* `edgeid` - (Required) The NSX Edge ID for the Distributed Logical Router (DLR) we wish to use.
* `edgeinterfaces` - (Required) The list of edge interfaces to connect to the DLR.

For each edge interface:
* `name` - (Required) The name of the edge interface we want to create on the DLR.
* `isconnected` - (Optional) Bool to handle connection to DLR
* `connectedtoid` - (Required) The ID of the virtual wire/logical switch (see [NSX Logical Switch](#nsx-logical-switch-resource).
* `interfacetype` - (Required) The interface type.
* `mtu` - (Required) Max transfer unit for the network.
* `addressgroups` - (Required) A list of address groups (*) - each item has these params:
  * `primaryaddress` - (Required) Gateway for network.
  * `subnetmask` - (Required) Subnet mask for network.

(*) Note: currently only one item is supported by NSX


