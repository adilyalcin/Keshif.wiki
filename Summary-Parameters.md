
## Core Parameters

### title
  string

### value
  string OR function
  
### description
  string

### type
  "categorical" or "interval"

## Display Parameters

## layout (panel)
  Values: "left" or "right" or "middle" or "bottom"

## collapsed:
  Values: true or false

## Categorical Parameters

### catTableName
  string

### catLabel
  string or function

### catTooltip
  string or function

### catSortBy
  custom

### catBarScale
  "scale_frequency" or "default"

### minAggrValue
  integer

## Interval Parameters

### intervalScale
  "linear" or "log"
  Notes: "step" and "time" scales are auto-applied based on data content, should not be specified

### unitName
  string
  Notes: Not effective for time-type

### optimumTickWidth
  integer
  Default: 50 (pixels)

### showPercentile
  true or false
  Note: Experimental

Notes:
* The API is case-dependant, specifying Title and TITLE does not work as specifying title.