#### Installation

These instructions were tested against version 1.8 of Go and Terraform version 0.8.8

Assuming that you have already got GOPATH setup
(see https://golang.org/doc/code.html for details). Do the following:

```bash
go get github.com/sky-uk/terraform-provider-nsx
```

This will also build the binary and add the `terraform-provider-nsx`
plugin into the `$GOPATH/bin`.

#### Example terraform template.

```terra
# Configure the VMware NSX Provider
provider "nsx" {
    nsxusername = "${var.nsx_username}"
    nsxpassword = "${var.nsx_password}"
    nsxserver = "${var.nsx_server}"
}

# Create a logical switch
resource "nsx_logic_switch" "OVP_1" {
    ...
}
```
