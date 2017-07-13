The EDGE_INTERFACE resource allows the creation and management of an edge
interface on the Distributed Logical Router (DLR).

#### Example Usage

```terra
resource "nsx_edge_interface" "edge_interface" {
    edgeid = "edge-50"
    name = "app_virtualwire_one"
    virtualwireid = "virtualwire-271"
    gateway = "10.10.10.1"
    subnetmask = "255.255.255.0"
    interfacetype = "internal"
    mtu = "1500"
}
```

#### Argument Reference

The following arguments are supported:

* `edgeid` - (Required) The NSX Edge ID for the Distributed Logical Router (DLR) we wish to use.
* `name` - (Required) The name of the edge interface we want to create on the DLR.
* `virtualwireid` - (Required) The ID of the virtual wire/logical switch (see [NSX Logical Switch](#nsx-logical-switch-resource).
* `gateway` - (Required) Gateway for network.
* `subnetmask` - (Required) Subnet mask for network.
* `interfacetype` - (Required) The interface type.
* `mtu` - (Required) Max transfer unit for the network.
* `index` - (Computed) the vnic index of the interface
