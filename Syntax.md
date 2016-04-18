### Config File

The top level config file that specifies resources to use for test.  Here the scope, test, provider, and options for running the test are defined.

```yaml
# endpoint where the docker daemon is being run.
# you can test this via 'docker -H 192.168.99.102:2376 info'
# if you are running on a mac then also 'check docker-machine ls' 
client:  https://192.168.99.100:2376

# scope file to use for test (see scope syntax below)
scope:  tests/simple/scope_small.yml

# test file to use (see test syntax below)
test: tests/simple/test_simple.yml

# provider of couchbase servers supported providers are
# (dev, docker, file)
provider: docker

# test options.
options:
  scale: 1   # passed to .Scale at runtime for scaling test
  skip_setup: false 
  skip_test: false
  skip_teardown: false
  repeat: 0  # set to -1 to run forever
```
