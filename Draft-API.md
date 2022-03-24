
This page is part of the [[Open Tree of Life Web APIs]].

| URL                                        | Verb   | Summary                |
| -------------------------------------------|--------|------------------------|
|[`/dates/node_dates/{SYNTH_NODE_ID}`](#node_date) | GET | Returns a dictionary with dates for that node for each dated study that aligns with that node in the synth tree|
|[`/dates/dated_node_dump`](#dated_node_dump) | GET | Returns a dictionary with metadata and node ages for every node in the syth tree for which there are dates|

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

### <a name="dated_tree"></a>dated_tree

```
curl -X POST https://dates.opentreeoflife.org/v4/dates/dated_tree -d '{"node_ids":["ott5329069", "ott7626128"]}'
```
```
curl -X POST https://dates.opentreeoflife.org/v4/dates/dated_tree -d '{"node_id":"mrcaott57890ott65740"}'
```

### <a name="dated_nodes_dump"></a>dates_dump

*Example command:*

```bash
curl -X GET https://dates.opentreeoflife.org/v4/dates/dated_nodes_dump
```


*Example result:*    
```json
{
  "metadata": {
    "synth_tree_about": {
      "date_created": "2021-06-18 11:13:49",
      "filtered_flags": [
        "barren",
        "environmental",
        "hidden",
        "hybrid",
        "inconsistent",
        "major_rank_conflict",
        "major_rank_conflict_inherited",
        "merged",
        "not_otu",
        "viral",
        "was_container"
      ],
      "num_source_studies": 1184,
      "num_source_trees": 1239,
      "root": {
        "node_id": "ott93302",
        "num_tips": 2392042,
        "taxon": {
          "name": "cellular organisms",
          "ott_id": 93302,
          "rank": "no rank",
          "tax_sources": [
            "ncbi:131567"
          ],
          "unique_name": "cellular organisms"
        }
      },
      "synth_id": "opentree13.4",
      "taxonomy_version": "3.3draft1"
    },
    "date": "2022-03-24",
    "phylesystem_sha": "22432cd981a395de804a3018fb8155b2b2474eb0"
  },
  "node_ages": {
    "mrcaott111030ott227303": [
      {
        "source_id": "pg_1969@tree4022",
        "age": 10.218035049772752,
        "source_node": "node750313"
      },
      {
        "source_id": "ot_2025@tree1",
        "age": 10.218035,
        "source_node": "node168"
      },
      {
        "source_id": "ot_409@tree2",
        "age": 12.163626,
        "source_node": "node56139"
      },
      {
        "source_id": "ot_254@Tr87680",
        "age": 17.272713,
        "source_node": "Tn12950583"
      },
      {
        "source_id": "pg_1952@tree3976",
        "age": 8.778131484661097,
        "source_node": "node743949"
      }
    ],
...
```