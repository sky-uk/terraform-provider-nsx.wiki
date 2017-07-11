The NSX Security Policy resource allows the creation of Security Policies for use by security groups. 

#### Example Usage

```terra
resource "nsx_security_policy" "web" {
       name = "tf_web_security_policy"
       description = "security policy for web role"
       precedence  = "55002"
       securitygroups = ["${nsx_security_group.web.id}"]
}
```

#### Argument Reference

The following arguments are supported:

* `name` - (Required) Name of security policy.
* `description` - (Optional) Description of policy.
* `precedence` - (Required) Importance of the rule.
* `securitygroups` - (Optional) Comma separated list of security groups to attach policy
 to.


***

### NSX_SECURITY_POLICY_RULE resource

The SECURITY_POLICY_RULE creates rules on security policies.

#### Example Usage

```terra
resource "nsx_security_policy_rule" "web" {
      name = "tf_web_security_policy_rule"
      securitypolicyname = "${nsx_security_policy.security_policy_web.name}"
      action = "allow"
      direction = "outbound"
      securitygroupids = ["${nsx_security_group.web.id}"]
      serviceids = ["${nsx_service.web.id}"]
}
```

#### Argument Reference

The following arguments are supported:

* `name` - (Required) Name of security policy rule.
* `securitypolicyname` - (Required) Name of policy to attach to.
* `action` - (Required) "ALLOW" or "BLOCK".
* `direction` - (Required) "OUTBOUND" or "INBOUND".
* `securitygroupids` - (Required for outbound direction) Comma separated list of groups to add rule to.
* `serviceids` - (Required) Comma separated list of services to apply.
