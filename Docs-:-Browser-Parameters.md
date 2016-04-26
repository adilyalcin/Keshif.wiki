### <a name="dirPath" href="#-domID">#</a> domID 
`string` HTML Dom element ID which will hold all the interface components (starting with # character).

### <a name="dirPath" href="#-source">#</a> source 
`object` describes the data source. Source parameter options are explained at [Docs-Loading Data](./Docs-:-Loading-Data)

### <a name="dirPath" href="#-summaries">#</a> summaries 
`Array` of summary descriptions. Facets are inserted in the order specified top to bottom. See [Docs-Summary Parameters](./Docs:-Summary-Parameters).

### <a name="dirPath" href="#-recordDisplay">#</a> recordDisplay 
`object - optional` Describes how records are displayed. See [Docs-List Parameters](./Docs-:-List-Parameters)

### <a name="dirPath" href="#-recordName">#</a> recordName 
`string - optional` Name of the primary item of your dataset. 

_Default_: The first table name in data source. 

### <a name="dirPath" href="#-categoryTextWidth">#</a> categoryTextWidth 
`integer - optional` width (in pixels) for left facet panel category label text. Make it wide enough so that all your labels are visible. You can <a href="#catLabelText">define</a> abbreviations to make your labels shorter too.

_Default_: 107 (pixels)

### <a name="dirPath" href="#-barChartWidth">#</a> barChartWidth 
`integer - optional` Width (in pixels) for left facet panel bar chart size. Setting it to zero will remove bar charts.

### <a name="dirPath" href="#-loadedCb">#</a> loadedCb 
`function - optional` Called after all the data sources are loaded and before charts & list are created. You can do any updates/bookkeeping on the data here.

### <a name="dirPath" href="#-readyCb">#</a> readyCb 
`function - optional` Called after all data sources are loaded and after charts & lists are created.
