The SECURITY_GROUP resource allows the creation of Security Groups for use by
service policies. Currently this will only have the one security tag to compare 
on within the group.

#### Example Usage
```terra
resource "nsx_security_group" "web" {
    name = "tf_security_group_web"
    scopeid = "globalroot-0"
    dynamicmembership {
        membershipcriterialist {
            membershipoperator = "OR"
            criteriadetails {
                criteriaoperator = "OR"
                key = "VM.SECURITY_TAG"
                value = "tag_name"
                criteria = "contains"
            }
            criteriadetails {
                criteriaoperator = "OR"
                key = "VM.SECURITY_TAG"
                value = "another_tag_name"
                criteria = "contains"
            }
        }
        membershipcriterialist { 
            membershipoperator = "OR"
            criteriadetails {
                criteriaoperator = "OR"
                key = "VM.SECURITY_TAG"
                value = "yet_another_tag_name"
                criteria = "contains"
            }
            criteriadetails {
                criteriaoperator = "OR"
                key = "VM.SECURITY_TAG"
                value = "again_yet_another_tag_name"
                criteria = "contains"
            }
        }
    }
}
```

#### Argument Reference

The following arguments are supported:

* `name` - (Required) The name you want to call this security group by.
* `scopeid` - (Required) The scopeid.
* `dynamicmembership` - (Required) List of dynamic criteria assigned to this security group.
* `membershipcriterialist` - (Required) List of membership criteria.
* `membershipoperator` - (Required) Operator used between criteria in a membership list.
* `criteriadetails` - (Required) List of attributes which makes up a criterion.
* `criteriaoperator` - (Required) The membership criteria match value.
* `key` - (Required) The key in which the criteria should use to match.
* `value` - (Required) The value in which the criteria should match.
* `criteria` - (Required) How the criteria should match.


