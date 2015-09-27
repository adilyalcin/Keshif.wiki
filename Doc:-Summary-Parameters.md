# Basic Summary Parameters

Basic parameters can be used anywhere a **summary** is referenced.

### title 
`string` The summary title shown in summary header, attribute list, result sorting, etc. Summaries can be indexed by name using (kshf.Browser).summaries_by_name[name]

### value
`string OR function` TODO

### description
`string` The description of what the summary presents, shown in the browser interface on the summary header by the info button.

### type
`"categorical" OR "interval"` This value is detected automatically depending on the retrieved record value for this summary, or whether type-specific attributes are set. There may be some cases where a conversion is necessary.

# Display Parameters

These parameters define where/how the summaries are displayed.

### layout (panel)
`"left" OR "right" OR "middle" OR "bottom"`

### collapsed
`true OR false` Whether the summary in the browser is collapsed (shown only by header) or not.

# Categorical Summary Parameters

### catTableName
`string` If defined, the retrieved value per record for this summary is used as look-up index in the catTableName.

### catLabel
`string OR function` 

### catTooltip
`string OR function`

### catSortBy
`custom`

### minAggrValue
`integer` If set, the categorical values are filtered by the aggregate value. Default is one (categories with at least one record are shown).

# Interval Summary Parameters

### intervalScale
`"linear" OR "log"`

Notes: "step" and "time" scales are auto-applied based on data content, should not be specified

### unitName
`string`
  Notes: Not effective for time-type

### optimumTickWidth
`integer`
  Default: 50 (pixels)

### showPercentile
`true OR false`
  Note: Experimental

# Record Sorting Parameters

### inverse
`true or false`

### unitName
`string`
Note: Not effective if the summary is based on time.

### label
`function`

Notes:
* The API is case-dependant, i.e. title-Title-TITLE are different, and only 'title' is correct.