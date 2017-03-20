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

**Run simple test with swarm provider**
```bash
./sequoia -provider swarm
```

