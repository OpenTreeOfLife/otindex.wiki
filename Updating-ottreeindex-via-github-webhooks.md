Curation activity on the OpenTree website needs to be reflected in the study index. This is the series of events that causes this to happen:

* Users add or edit studies and trees through the [OpenTree curation interface](https://tree.opentreeoflife.org/curator)
* The web application uses phylesystem-api to push the changes to the appropriate shards of the [phylesystem repo](https://github.com/OpenTreeOfLife/phylesystem) on GitHub. 
* The push triggers a webhook in the shard (here is an [example in the phylesystem-1 shard](https://github.com/OpenTreeOfLife/phylesystem-1/settings/hooks)).
* The webhook calls the (unpublicized) phylesystem-api method `http://api.opentreeoflife.org/phylesystem/search/nudgeIndexOnUpdates` ([code here](https://github.com/OpenTreeOfLife/phylesystem-api/blob/c15fad29eaf36ac2b5dbb724bfc471297e23ffc2/controllers/search.py#L58))
* phylesystem-api passes a list of the study URLs to add, update, or delete to the index
* the index updates the database as necessary