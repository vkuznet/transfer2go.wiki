# Examples

## Configuration example
Configuration file is JSON based and contains the following fields:
- catalog, a name of catalog configuration file
- protocol, a name of protocol to be used by the agent, e.g. srmv2
- backend, a backend end-point
- tool, a unix path to internal tool used for transfer, e.g. /usr/bin/bla
- mfile, name of the metrics file, i.e. file where various agent's metrics will be stored
- minterval, a metrics interval, i.e. how often agent metrics values will be acquired
- verbose, verbosity level
- name, a name of the agent (a node name in PhEDEx)
Here is an example of such file with simple UNIX cp command as internal tool.
```
{
    "catalog":"catalog.json",
    "protocol":"cp",
    "backend":"/tmp/vk",
    "tool":"/bin/cp",
    "url":"http://localhost:8989",
    "mfile":"metrics.log",
    "minterval":60,
    "verbose":0,
    "name":"T4_vkair"
}
```

### Catalog example
A catalog file is simple JSON file which describes catalog nature, e.g.
```
{
    "type":"sqlite3",
    "uri":"/path/catalog.db"
}
```
Here it is SQLite database (type sqlite3) and its uri. The Catalog file may contain also Login/Password/Owner fields necessary for other databases.

## Server examples
```
# start the server on port 8989 and use configuration file
transfer2go -port -config config.json

# start the server on port 8987 with given config file
# as well as provide registration end-point (another agent where this one will be registered)
# and increase verbosity level
transfer2go -port 8987 -config config.json -register http://localhost:8989 -verbose 1
```

### Client examples
```
# upload local file (myfile) to specific agent (http://localhost:8989)
# and place it on T4 node as /store/file.root logical file name
transfer2go -agent http://localhost:8989 -src=myfile -dst=T4:/store/file.root

# place request to agent (http://localhost:8989) to transfer file (/store/file.root) from T4 node to another node (T4_vk)
transfer2go -agent http://localhost:8989 -src=T4:/store/file.root -dst=T4_vk

```

we also may acquire some info about running agents via plain HTTP requests, e.g.
```
# get dump of agent TFC (Trivial File Catalog)
curl http://localhost:8987/tfc

# get status of specific agent
curl http://localhost:8987/status
```

and, we can update running agent:
```
# change agent's protocol to new one
curl -X POST -d '{"protocol":"srm", "backend":"srmv2", "tool":"/opt/VDT/srm-client-lbnl/bin/srmcp"}' http://localhost:8989/protocol

# reset agent's protocol to default one (http)
curl http://localhost:8989/reset
```