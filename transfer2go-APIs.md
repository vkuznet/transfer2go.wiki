## transfer2go APIs
here we provide a list of supported RESTtful APIs for transfer2go

### GET APIs
GET APIs may be used by any client, e.g. curl, to acquire information about the agent.

- URL/status, return status of the agent, e.g.
```
curl URL/status
{"url":"http://localhost:8989","name":"T4_vkair","ts":1486510397,"tc":0,"catalog":"sqlite3","protocol":"http","backend":"/tmp/vk/store","tool":"/bin/cp","toolopts":"","agents":{"T4_vkair":"http://localhost:8989"},"addrs":["fe80::1","fe80::9ae0:d9ff:fe80:de89","192.168.0.41","fe80::c410:e2ff:fea9:b24f"]}
```
- URL/agents, return list of registered agents
```
{"T4_vkair":"http://localhost:8989"}
```
- URL/files, return list of files in the agent
```
["/store/file.root","/store/file2.root","/store/file3.root"]
```
- URL/reset, reset agent to default HTTP protocol
- URL/tfc, return list of TFC records
```
[{"lfn":"/store/file.root","pfn":"/Users/vk/Work/Languages/Go/gopath/src/github.com/vkuznet/file.root","dataset":"/a/b/c","block":"abc-123","bytes":5852,"hash":"2b49f770"},{"lfn":"/store/file2.root","pfn":"/Users/vk/Work/Languages/Go/gopath/src/github.com/vkuznet/file2.root","dataset":"/a/b/c","block":"abc-123","bytes":107,"hash":"ef9f2302"},{"lfn":"/store/file3.root","pfn":"/Users/vk/Work/Languages/Go/gopath/src/github.com/vkuznet/file3.root","dataset":"/a/b/c","block":"abc-123","bytes":428,"hash":"9a9782ca"}]
```

### POST APIs
All POST APIs are used internally and will not be visible for end-clients.

- URL/tfc, upload TFC records to the agent, client should send a list of TFC.CatalogEntry
- URL/upload, upload TransferRecord record and send back catalog entry to recipient, used internally by HTTP transfer protocol to transfer a file from one agent to another. Client should set appropriate header with CatalogEntry and provide pfn to transfer
- URL/request, initiate transfer work for given request
- URL/register, register agent with another one
- URL/protocol, modify agent protocol, client may send a protocol request to switch agent protocol
- URL/action, apply action to the agent, e.g. pulltransfer or pushtransfer which initiate transfer for given request