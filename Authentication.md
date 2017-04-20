## Authentication

The NSX provider offers flexible means of providing credentials for
authentication.  The following methods are supported, in this order and
explained below:

* Static credentials
* Environment variables

### Static credentials

Static credentials can be provided by adding `nsxusername`, `nsxpassword`
and `nsxserver` in-line in the nsx provider block:

Usage:

```terra
provider "nsx" {
    nsxusername = "username"
    nsxpassword = "password"
    nsxserver = "apnsx020"
}
```

### Environment variables

You can provide your credentials via NSXUSERNAME, NSXPASSWORD and NSXSERVER
environment variables, representing your user name, password and NSX server
respectively.

```terra
provider "nsx" {}
```

Usage:

```bash
$ export NSXUSERNAME='username'
$ export NSXPASSWORD='password'
$ export NSXSERVER='apnsx020'
$ terraform plan
```
