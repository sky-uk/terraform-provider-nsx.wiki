The firewall exclusion resource allows a VM to be excluded from the nsx firewall.

#### Example Usage

```terra
resource "nsx_firewall_exclusion" "testvm" {
    moid = vm-123
}
```

#### Argument Reference

The following argument is supported:
 
* `moid` - (Required) The MOID of the VM..