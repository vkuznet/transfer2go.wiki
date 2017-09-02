## Introduction
To perform the tests we need 3 nodes, the main agent (coordinator), the source agent (which keeps our data) and destination agent (where we'll relocate the data). We define them as following:

```
mainhost=host1.cern.ch # change to your host name
sourcehost=host2.cern.ch # change to your host name
desthost=host3.cern.ch # change to your host name.
```

Each host should have transfer2go executable which can be obtained as
```
git clone git@github.com:vkuznet/transfer2go.git
```

You may compile code as simple as running `make` within transfer2go area.

There is a pair of configuration files per given host `test/catalog/main.json` and  `test/config/main.json`, and similar for source and destination hosts.

Before running the code you need to have local DB setup, make it as following:
```
sqlite3 <dbFileName> < static/sql/sqlite3/schema.sql
```

and place these db files into test/catalog area

If you don't have complete access to agent's ports you need to setup SSH tunnels to them:

---------------------------- Setup ---------------------------

### Setting up SSH tunnels
```
$ ssh -S none -L 8000:localhost:8000 source-server.cern.ch -fN  # from uibo-cms-02.cr.cnaf.infn.it to source-server
$ ssh -S none -L 8989:localhost:8989 main-agent.cern.ch -fN     # from uibo-cms-02.cr.cnaf.infn.it to main-agent

# Also, make ssh tunnel between main-agent to source and source to main-agent. 
# If you will not then you need to modify ip addresses manually. 
$ ssh -S none -L 8989:localhost:8989 main-agent.cern.ch -fN     # from source-server to main-agent
$ ssh -S none -L 8000:localhost:8000 source-server.cern.ch -fN  # from main-agent to source-sercer
```

### Starting main agent
```
$ ssh $mainhost
# cd transfer2go area
$ bash supervisor.sh ./transfer2go -config test/config/main.json -auth=false
```

### Starting destination agent
```
$ ssh $desthost
# cd transfer2go area
$ bash supervisor.sh ./transfer2go -agent http://localhost:8989 -config test/config/destination.json -auth=false
```

### Start source agent
```
$ ssh $sourcehost
# cd transfer2go area
$ bash supervisor.sh ./transfer2go -config test/config/source.json -auth=false -agent http://localhost:8989
```

### Register data in source agent
```
# Create a fake file on source-server (prefered location: /mnt/volume). 
# Modify records.json file situated under the folder /transfer2go/test/data/records.json to point to that fake file.
# Run the following command to register files to source-server.
$ ./transfer2go -register=test/data/records.json -agent=http://localhost:8000 -auth=false

# Sometimes due to the ssh tunnel you can't directly submit the post request int that case use this script to register fake request.
link - https://gist.github.com/rishiloyola/45bbea8ccfcf86712fb1bcdaa7788697
```


### Submit request from your browser
```
# Make ssh tunnel between your machine and lxplus. or to access html interface
$ ssh -D 8123 -f -C -q -N rshah@188.184.91.238

# After registering request open this url to approve the request
url - http://main-agent.cern.ch:8989/html/main.html
```