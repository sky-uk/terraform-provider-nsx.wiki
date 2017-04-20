The SECURITY_GROUP resource allows the creation of Security Groups for use by
service policies. Currently this will only have the one security tag to compare 
on within the group.

#### Example Usage

```terra
resource "nsx_security_group" "web" {
    name = "tf_security_group_web"
    scopeid = "globalroot-0"
    setoperator = "OR"
    criteriaoperator = "OR"
    criteriakey = "VM.SECURITY_TAG"
    criteriavalue = "tag_name"
    criteria = "contains"
}
```

#### Argument Reference

The following arguments are supported:

* `name` - (Required) The name you want to call this security group by.
* `scopeid` - (Required) The scopeid.
* `setoperator` - (Required) Set is used to combine the result of the dynamic set(s) evaluated previously with the result of this dynamic set. The possible values for this field are "AND" and "OR".
* `criteriaoperator` - (Required) The operator for the criteria. 
* `criteriakey` - (Required) The key in which the criteria should use to match.
* `criteriavalue` - (Required) The value in which the criteria should match.
* `criteria` - (Required) How the criteria should match.

