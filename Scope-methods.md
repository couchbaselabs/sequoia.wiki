### Overview
Scope methods are used to help tests access scope resources without knowing specifics such as IP address, Ports, Bucket name, etc..   These are defined [lib/template.go](https://github.com/couchbaselabs/sequoia/blob/master/lib/template.go) and work in conjunction with [golang text/template](https://golang.org/pkg/text/template/) to create dynamic tests that can adopt to various scopes.

### Getting Servers
The following methods can be used by tests to access server resources from scope.  For the sake of example assume the following 6x2 xdcr scope is defined:


```yaml

buckets:
  -
      name: default
      ram: 70% 
  -
      name: other 
      ram: 30% 
  -
      name: remote
      ram: 70% 

servers: # each server tag represents a cluster
  -
      name: local
      count: 6
      ram: 40% 
      rest_username: Administrator
      rest_password: password
      data_path: "/data"
      index_path: "/data"
      init_nodes: 6
      buckets: default,other
  -
      name: remote
      count: 2
      ram: 50% 
      rest_username: Administrator
      rest_password: password
      data_path: "/data"
      init_nodes: 2
      buckets: remote
```

**.Nodes:**

Generates a list of all nodes defined in the scope.  This example shows piping the output into the 'net' method to filter just the ip address of the 1st node in the list.

```yaml
command: "-U  {{.Nodes | net 0}} -B 100 -t 1 -c 10"   # ip local-1
```


**.Cluster:**
Generates a list of all nodes defined within the first cluster from the scope.

```yaml
command: "-U  {{.Cluster 1 | net 0}} -B 100 -t 1 -c 10"  # ip of remote-1
```