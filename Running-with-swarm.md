## **Quick Start**

**Configure a local swarm**

```bash
# init
docker swarm init

# get node ID
docker node ls -q
> 06sdvc8sv9aq37ac8zag0lu6s

# add node to the 'client' zone 
docker node update  --label-add "zone=client"  <node_id>
```

**Run simple test**
```bash
# the client will detect that local host is swarm
# and start containers as swarm service
./sequoia 
```

**Run simple test against couchbase vms**
```bash
# clients started in the swarm will target
# the addresses in providers/file/default.yml
./sequoia -provider file:default.yml
```

## **Swarm Clustering**
...