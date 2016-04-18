### Overview
Scope methods are used to help tests access scope resources without knowing specifics such as IP address, Ports, Bucket name, etc..   These are defined [lib/template.go](https://github.com/couchbaselabs/sequoia/blob/master/lib/template.go) and work in conjunction with [golang text/template](https://golang.org/pkg/text/template/) to create dynamic tests that can adopt to various scopes.

### Getting Servers
The following methods can be used by tests to access server resources from scope.  For the sake of example assume the following scope is defined
`



**.Nodes:**

`
command: "-U  {{.Nodes | net 0}} -B 100 -t 1 -c 10"
`

Generates a list of all nodes defined in the scope.  This example shows piping the output into the 'net' method to filter just the ip address of the 1st node in the list.

**.Cluster:**

`
command: "-U  {{.Cluster <N> | net 0}} -B 100 -t 1 -c 10"
`

Generates a list of all nodes defined within the first cluster from the scope.

