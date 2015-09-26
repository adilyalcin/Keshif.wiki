# Basic Summary Parameters

Basic parameters can be used anywhere a **summary** is referenced.

### title 
*string*
Reference the summary with the title.

* Shown in summary header, attribute list, result sorting, etc.
* Summaries can be indexed by name using (kshf.Browser).summaries_by_name[name]

### value
*string OR function*

### description
*string*

### type
*"categorical" or "interval"*

## Display Parameters

## layout (panel)
*"left" or "right" or "middle" or "bottom"*

## collapsed
*true or false*

# Categorical Summary Parameters

### catTableName
*string

### catLabel
*string or function

### catTooltip
*string or function

### catSortBy
*custom

### catBarScale
*"scale_frequency" or "default"

### minAggrValue
*integer

# Interval Summary Parameters

### intervalScale
*"linear" or "log"*
  Notes: "step" and "time" scales are auto-applied based on data content, should not be specified

### unitName
*string*
  Notes: Not effective for time-type

### optimumTickWidth
*integer*
  Default: 50 (pixels)

### showPercentile
*true or false*
  Note: Experimental

# Record Sorting Parameters

### inverse
*true or false*

### unitName
*string*
Note: Not effective if the summary is based on time.

### label
*function*


Notes:
* The API is case-dependant, i.e. title-Title-TITLE are different, and only 'title' is correct.