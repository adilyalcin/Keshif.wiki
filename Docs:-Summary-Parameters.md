## Core Summary Parameters

Core parameters can be used anywhere a summary is defined or referenced.

### <a name="name" href="#name">#</a> name
`string` The summary title shown in summary header, attribute list, record sorting, etc. If the records have an attribute with the same name, then that value is used to create the summary. If not, the "value" parameter also needs to be specified. 

_Note_: Summaries can be indexed in JS using (kshf.Browser).summaries_by_name[name]

_Default_: None

### <a name="value" href="#value">#</a> value
`string OR function` TODO

### <a name="description" href="#description">#</a> description
`string` The description of the data (attribute) presented in the summary. This is shown in the summary header (i) info button mouse-over.

_Default_: No description

_Example_: `{name: "Carat", description: "Weight of the diamond"}`

## Display Parameters

### <a name="panel" href="#panel">#</a> panel
`"left" OR "right" OR "middle" OR "bottom"` The browser panel that this summary will be inserted to. The order of summary within a panel depends on its position in the summary specifications.

_Default_: left

### <a name="collapsed" href="#collapsed">#</a> collapsed
`true OR false` If set to true, the summary will be collapsed (only header / name shown).

_Default_: false

# Categorical Summary Parameters

### <a name="catSplit" href="#catSplit">#</a> catSplit
`string OR regular expression` If defined, the retrieved value per record is split using the provided string or regular expression to generate multiple values for each record. For example, splitting "A+B+C" by "+" creates three separate values for this record: "A","B","C". The relationships between these values can be explored using the set-pair matrix, shown when the "tag" icon in upper right corner of the summary is clicked.

_Examples_:

```javascript
// splits by ", "
{ name: "Keywords", catSplit: ", "} 
// splits by regular expression that requires a comma and an optional space that follows
{ name: "Co-Author", catSplit: /,\b/g } 
```

### <a name="catTableName" href="#catTableName">#</a> catTableName
`string` If defined, the retrieved value per record is used as look-up index in the catTableName table.

_Default_: None

### <a name="catLabel" href="#catLabel">#</a> catLabel
`object OR string OR function` If you have a separate table that describes labels or if you want to use abbreviations, you can define a function which returns the label of a given category. If defined as a function, the categorical value (label) is available as `this.id` ("id").

_Default_: "id"

_Example_: `{ name: "Fatal?", catLabel: { Y: "Yes", N: "No"} }` Here, the data includes "Y" and "N" values for "Fatal?" attribute. The summary converts the labels from Y->Yes , and N->No.

_Example_: `{ name: "Road Surface Condition", catTableName: "RoadSurface", catLabel: "name"}` This summary show record attributes called "Road Surface Condition", looks-up in a table called "RoadSurface", and returns the "name" attribute in this lookup table to display the value on the browser.

_Example_: `... catLabel: function(){ return getMonthNameFromNumber(this.id); } ... ` This function gets a numeric value (a month index), and uses a lookup function to return the string representation of the month.

###<a name="catTooltip" href="#catTooltip">#</a>  catTooltip
`string OR function` The tooltip is shown on mouse-over on the categorical value. You can use this function to define the text shown as tooltip. Similar to catLabel parameter.

_Default_: None

###<a name="catSortBy" href="#catSortBy">#</a> catSortBy
`custom` TODO

_Default_: None

_Examples_:

```javascript
{ name: "Population", catSortBy: [ "1,000-10,000", "10,000-25,000", "25,000-50,000", "50,000+"] },
// _demo.Month_id is an array that describes month order
 { name: "Month", catSortBy: _demo.Month_id }, 
// sort by number
 { name: "Cylinders", catSortBy: "id" }, 
// sort by (integer) value
 { name: "Session", catSortBy: "id", catLabel: {1: "1st", 2: "2nd"} },
// multiple sorting options
 ..., catSortBy: [ { name: "# of Screenings" }, { name: "Close to me", value: function(){ return ...; } } 
```

###<a name="minAggrValue" href="#minAggrValue">#</a>  minAggrValue
`integer` If set, the categorical values are filtered by the aggregate value. Default is one (categories with at least one record are shown).

## Interval Summary Parameters

###<a name="scaleType" href="#scaleType">#</a> scaleType
`"linear" OR "log"`

Notes: "step" and "time" scales are auto-applied based on data content, should not be specified

###<a name="unitName" href="#unitName">#</a> unitName
`string`

_Default_: None

_Note_: Not effective for time-type

###<a name="timeFormat" href="#timeFormat">#</a> timeFormat
`string`

Converts the value to a date object using the format specified. The format specification is [d3.time.format](https://github.com/mbostock/d3/wiki/Time-Formatting).

_Default_: None

_Examples_:

    { name: "Year" timeFormat: "%Y" },
    { name: "Date", timeFormat: "%m/%d/%Y" },
    { name: "Start Date", timeFormat: "%b-%y }

###<a name="optimumTickWidth" href="#optimumTickWidth">#</a> optimumTickWidth
`integer`

_Default_: 50 (pixels)

###<a name="showPercentile" href="#showPercentile">#</a> showPercentile
`true OR false` TODO - Note: Only applicable for number summaries.

###<a name="unitName" href="#unitName">#</a> unitName
`string`
Note: Only applicable for number summaries.

### label
`function`

# Record View Parameters

### autoExpandMore

_Default_: True

### <a name="sortColWidth" href="#sortColWidth">#</a> sortColWidth
`integer` TODO

### <a name="textSearch" href="#textSearch">#</a> textSearch
`string OR summaryBlock` TODO

### <a name="displayType" href="#displayType">#</a> displayType
`list OR grid` TODO

### <a name="recordView" href="#recordView">#</a> recordView
`string OR function` Function that takes a data record, and returns an html describing how an item should appear on the display.

### <a name="sortingOpts" href="#sortingOpts">#</a> sortBy
TODO

### <a name="onDOM" href="#onDOM">#</a> onDOM
`function` TODO

### <a name="detailsToggle" href="#detailsToggle">#</a> detailsToggle
`"one" OR "zoom" OR "off"`

_Default_: "off"

### <a name="showRank" href="#showRank">#</a> showRank
`true OR false`

# Not Used

### <a name="dirPath" href="#-type">#</a> type
`"categorical" OR "interval"` This value is detected automatically depending on the retrieved record value for this summary, or whether type-specific attributes are set. There may be some cases where an explicit conversion is necessary.

Notes:
* The API is case dependent, i.e. title-Title-TITLE are different, and only 'title' is correct.