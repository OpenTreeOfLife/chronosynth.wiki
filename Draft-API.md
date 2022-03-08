Source trees are associated with studies (publications), and one study can contain multiple trees. OpenTree uses a Git repository of NexSON files as the central document store, called [phylesystem](https://github.com/OpenTreeOfLife/phylesystem). Code for an API for the OpenTree treestore is in [this Github repository](https://github.com/OpenTreeOfLife/phylesystem-api) and there is detailed [documentation of the datastore API](https://github.com/OpenTreeOfLife/phylesystem-api/blob/master/docs/README.md). We also have a [study index in neo4j](https://github.com/OpenTreeOfLife/oti) that provides methods that search across studies.




This page is part of the [[Open Tree of Life Web APIs]].

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/dates/node_dates/{SYNTH_NODE_ID}`](#node_date) | GET | Returns a dictionary with dates for that node for each dated study that aligns with that node in the synth tree|
### <a name="node_dates"></a>node_dates
If no dated trees in phylesystem have a node that aligns with that synth node (which is true for most nodes in the tree) it will return a dictionary {'ot:source_node_ages':[]}


**Input parameters**

*Parameters with bold type definitions are required.*

* `node` : (string) A synth node id

**Output parameters**
a dictionary with the keys
* `query` : queried node
* `synth_node_id` : node returned from synth tree
* `ot:source_node_ages`: [list of dictionaries, with keys as below]
 - `age`: (float) 
 - `source_id` : (string) study_id@tree_id
 -  `source_node` : (string) index of matched node in source tree
 - `time_unit` : (string) time unit

*Example command:*

```bash
$ curl -X GET https://dates.opentreeoflife.org/v4/dates/synth_node_age/mrcaott1000311ott3643727 -H "content-type:application/json"

```

*Example result:*    
```json
{"query": "mrcaott1000311ott3643727", "synth_node_id": "mrcaott1000311ott3643727", "ot:source_node_ages": [{"age": 9.325001, "source_id": "ot_1592@tree1", "source_node": "node22956"}]}
 ```


## Dated Tree
```
curl --insecure -X POST https://dates.opentreeoflife.org/v4/dates/dated_tree -d '{"node_ids":["ott5329069", "ott7626128"]}'
```
```
curl --insecure -X POST https://dates.opentreeoflife.org/v4/dates/dated_tree -d '{"node_id":"mrcaott57890ott65740"}'
```
