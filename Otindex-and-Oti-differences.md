We have tried to replicate the OTI [v3 API study methods](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3) in otindex. There are a few differences, some incompatible, described here. Many of the differences are due to deprecated (or proposed but never implemented) NeXSON properties. You can see details about the NeXSON properties in [this google spreadsheet](https://docs.google.com/spreadsheets/d/1JYmMTdhfLJ5nYbJqS-BaVkZ87AmwXH7BxKv3pCx16bo/edit#gid=401359824).

# find_studies

# find_trees

# properties

Method lists the searchable properties for trees and studies. 

    $ curl -X POST https://api.opentreeoflife.org/v3/studies/properties

The biggest change is that otindex can search on **any** top-level study or tree property in phylesystem. See [this peyotl script](https://github.com/OpenTreeOfLife/peyotl/blob/master/scripts/phylesystem/ot_phylesystem_list_study_tree_properties.py) for a list of all properties. 

Oti returns 19 study properties (17 documented) and 18 tree properties (17 documented). Otindex returns 10 study properties and 9 tree properties (noting that we don't return the full list of all properties in phylesystem).  

**Deprecated study properties** (returned as searchable by oti, but never actually implemented): `ot:studyModified`, `ot:focalCladeOTTId`, `ot:studyLastEditor`, `ot:studyLabel`, `ot:authorContributed`, `ot:studyUploaded`, `ot:focalCladeTaxonName`, `is_deprecated`

**Deprecated tree properties** (returned as searchable by oti, but never actually implemented): `ot:treeModified`, `is_deprecated`, `ot:treeLastEdited`

The following 'tree' properties are actually properties of OTUs; not implemented in otindex: `ot:treebaseOTUId`, `ot:originalLabel`, 

**Other changes**:

* multi-value properties (such as `ot:curator` or `ot:tag`) have all values in the database, not just one of the values
* the `oti_tree_id` property was an internal database identifier that concatenated the study_id and tree_id. In Otindex, we store the NeXSON tree_id and study_id separately, and use both pieces of information to identify a tree. 
* `ot:comment` is a study-level property, and therefore not returned in the list of tree properties
* can call this method with POST or with GET


