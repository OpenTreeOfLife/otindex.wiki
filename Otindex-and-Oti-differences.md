We have tried to replicate the OTI [v3 API study methods](https://github.com/OpenTreeOfLife/germinator/wiki/Studies-API-v3) in otindex. There are a few differences, some incompatible, described here. Many of the differences are due to deprecated (or proposed but never implemented) NeXSON properties. You can see details about the NeXSON properties in [this google spreadsheet](https://docs.google.com/spreadsheets/d/1JYmMTdhfLJ5nYbJqS-BaVkZ87AmwXH7BxKv3pCx16bo/edit#gid=401359824).

# find_studies

# find_trees

# properties

Method lists the searchable properties for trees and studies. 

    $ curl -X POST https://api.opentreeoflife.org/v3/studies/properties

Oti returns 19 study properties (17 documented) and 18 tree properties (17 documented). Otindex returns 10 study properties and 9 tree properties. The following properties are deprecated with Otindex: 


