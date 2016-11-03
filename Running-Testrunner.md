### Getting Started
Sequoia can be used to quickly spin up a clean set of containers for use with testrunner.  The following command demonstrates how we can quickly run the basic build sanity test:
```bash
./sequoia -scope tests/testrunner/scope_4Nodes.yml -test tests/testrunner/test_buildSanity.yml -log_level 2
```
Notice that the scope file and test file have already been checked into the sequioa repository.  Where the contents of the test_buildSanity.yml is simply defining the testrunner command we want to run.
```yaml
# run build sanity
- image: sequoiatools/testrunner
  command: "-i b/resources/4-nodes-template.ini -c conf/py-multi-node-sanity.conf -p get-cbcollect-info=True"
  wait: true
```

### Running a different test

If instead you wanted to run a different testrunner test, you should provided the -test option with a YAML file that defines the test you want to run.  For example, to run just a single LLW test:
```yaml
# run LLW
- image: sequoiatools/testrunner
  command: "-i b/resources/4-nodes-template.ini -t epengine.lww_stats.LWWStatsTests.test_drift_stats,conflict_resolution=lww -p get-cbcollect-info=True"
  wait: true
```

### For Large Clusters

The defaults here all use 4 containers.  This is specified in the YAML file which is being passed to the -scope option.  When you want to create more containers for use in your tests then you will need to increase the 'count' variable in your scope file.  For instance, here is how you would define a 10 node cluster for use with testrunner.

```yaml
servers: # define 10 servers
  -
     name: local.st.couchbase.com
     ram: 50%
     count: 10
     rest_username: Administrator
     rest_password: password
     rest_port: 8091
     init_nodes: 1

buckets: # define 1 bucket with 'scale' design-doc
  -
    name: default
    ram: 75%
    replica: 1
    type: couchbase

```

Where 'count: 10' is defined.  Note: you will also need to make sure that your test yml is providing a 10 node ini as testrunner relies on the ini file at runtime.  The scope file is simply making the resources available to testrunner.


### Debugging!

You can keep containers alive after test has finished by passing the **--skip_cleanup** option to Sequoia.  By keeping them from being removed you can later attach and debug any errors that occurred during the test.  This applies for both couchbase and testrunner containers.

For instance, let's say you have a test that is failing.  You can always attach to it's command line and re-run testrunner to do hands on debugging.

Step 1: Get the testrunner container id
```bash
docker ps | grep testrunner
8a32db881e3f        sequoiatools/testrunner   "./testrunner -i b/re"    2 minutes ago       Up 2 minutes                                                                                                                                   modest_bartik
```

Step 2: Enter into testrunner container 
```bash
docker exec -it  8a32db881e3f bash
```

Step 3: Re-run the test (may want to add any breakpoints prior to this)
```bash
# lww test
./testrunner -i b/resources/4-nodes-template.ini get-cbcollect-info=True -t epengine.lww_stats.LWWStatsTests.test_drift_stats,conflict_resolution=lww
```



