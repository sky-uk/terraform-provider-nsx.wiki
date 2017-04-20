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
    nsxusername = "username"
    nsxpassword = "password"
    nsxserver = "nsx_server_address"
}

# Create a logical switch
resource "nsx_logic_switch" "OVP_1" {
    ...
}
```

create a terraform template file named 'demo-nsx.tf' with above content, and update the nsx_server and username, and password variables with actual values for your environment.

Run the terraform plan command to see it can communicate with VSphere NSX and produce a plan output.
```
terraform plan
```

if the above command worked properly, it should output a terraform plan outlining the NSX resources it's going to create, you can execute the apply command to implement the plan.

```
terraform apply
```