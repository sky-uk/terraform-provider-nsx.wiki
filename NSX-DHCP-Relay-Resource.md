The DHCP_RELAY resource allows the creation and management of a DHCP
relay for an edge interface on the Distributed Logical Router (DLR).
All the CRUD functionalities are currently implemented.
#### Example Usage

```terra
resource "nsx_dhcp_relay" "name_for_resource" {
  ipsets = ["ipset-3"]
  fqdn = ["testdomain.paas.bskyb.com","testdomain2.paas.bskyb.com"]
  edgeid       = "edge-5"
  dhcpserverip = ["10.152.160.11","10.152.160.12"]
  agent {
       vnicindex="9"
       giaddress="10.72.232.200"
  }
}
```

#### Argument Reference

The following arguments are supported:
* `ipsets` - (Optional) - A list containing the  ID of one ore more ipset objects  
* `fqdn`   - (Required) - A list of up to 2 fqdns 
* `edgeid` - (Required) The NSX Edge ID for the Distributed Logical Router (DLR) we wish to use.
* `dhcpserverip` (Required) - A list of the IP address of the DHCP servers to have requests
relayed to.
* `agent` - (Required) The  DHCP agents to use
   * `vnicindex` - (Required) The VNIC Index.
   * `giaddress` - (Required) The GIAddress is the IP address of the gateway on the edge interface 


There is a builtin limitation on the API, that can be considered a pitfall while writing terraform templates, the number of ip addresses in ipsets + dhcpserverip cannot be greater than 16. 
 
