### <a name="dirPath" href="#-domID">#</a> domID 
`string` HTML Dom element ID which will hold all the interface components (starting with # character).

### <a name="dirPath" href="#-source">#</a> source 
`object` describes the data source. Source parameter options are explained "here":./Documentation-:-Data-Source-Parameters =:

### <a name="dirPath" href="#-summaries">#</a> summaries 
`Array` of summary descriptions. Facets are inserted in the order specified top to bottom.  Summary parameters are [described here](Docs:-Summary-Parameters)

### <a name="dirPath" href="#-itemName">#</a> itemName 
`String` Name of the primary item of your dataset. 

_Default_: The first sheet name in data source. 

### <a name="dirPath" href="#-categoryTextWidth">#</a> categoryTextWidth 
`integer` width (in pixels) for left facet panel category label text. Make it wide enough so that all your labels are visible. You can <a href="#catLabelText">define</a> abbreviations to make your labels shorter too.

_Default_: 107 (pixels)

### <a name="dirPath" href="#-barChartWidth">#</a> barChartWidth 
`integer` Width (in pixels) for left facet panel bar chart size. Setting it to zero will remove bar charts.

### <a name="dirPath" href="#-itemDisplay">#</a> itemDisplay 
`object` describing list display settings. List parameter options are explained [here]:(./Documentation-:-List-Parameters)

### <a name="dirPath" href="#-loadedCb">#</a> loadedCb 
`function` Called after all the data sources are loaded and before charts & list are created. You can do any updates/bookkeeping on the data here.

### <a name="dirPath" href="#-readyCb">#</a> readyCb 
`function` Called after all data sources are loaded and after charts & lists are created.
