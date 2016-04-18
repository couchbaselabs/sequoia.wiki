### Overview
Scope methods are used to help tests access scope resources without knowing specifics such as IP address, Ports, Bucket name, etc..   These are defined [lib/template.go](https://github.com/couchbaselabs/sequoia/blob/master/lib/template.go) and work in conjunction with [golang text/template](https://golang.org/pkg/text/template/) to create dynamic tests that can adopt to various scopes.


### Server Methods

**net**

Helper method to resolve ip address of the server names used by scope.  This method often used at the end of a pipeline as seen below.

**.Nodes:**

Generates a list of all nodes defined in the scope.  This example shows piping the output into the 'net' method to filter just the ip address of the 1st node in the list.

```yaml
# first node ip
command: "-U  {{.Nodes | net 0}}"
```


**.Cluster:**

Generates a list of all nodes defined within the first cluster from the scope.

```yaml
# first node in cluster 1
command: "-U  {{.Cluster 1 | net 0}}"
```

**.Orchestrator**

Shortcut to get IP address of first node in the first cluster

```yaml
# first node in cluster 0
command: "-U  {{.Orchestrator}}"
```

**.Service**

Generates a list of all nodes with the specified service (requires v4.0+).  Any service recognized by couchbase can be used such as 'kv' 'n1ql', 'view', 'fts'.

```yaml
# run cbq against first query node 
image: sequoiatools/cbq
command: "-e=http://{{.Nodes | .Service `n1ql` | net 0}}:8093 ..."
```

**.QueryNode**

Shortcut to get first query node from the cluster

```yaml
# run cbq against first query node 
image: sequoiatools/cbq
command: "-e=http://{{.QueryNode}}:8093 ..."
```


**.NthQueryNode**

Shortcut to get Nth query node from the cluster, where N=0 is the first query node.

```yaml
# run cbq against second query node 
image: sequoiatools/cbq
command: "-e=http://{{.NthQueryNode 1}}:8093 ..."
```

**.DataNode**
Shortcut to get first data node from the cluster

```yaml
# view queries on data node 
command: "query --host {{.DataNode}} --ddoc scale ..."
```


**.NthDataNode**

Shortcut to get Nth data node from the cluster, where N=0 is the first data node.

```yaml
# run view queries against forth data node 
command: "query --host {{.NthDataNode 4}} --ddoc scale..."
```

### Bucket methods
**.BucketName**

