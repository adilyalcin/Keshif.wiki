# Goals

* Keep it simple.
* Keep it readable.
* Keep it small / compact.
* Keep it consistent.

# Formatting

Numeric Data 
* Remove the unit-names from the columns. If you list price of cellphones, do not encode price as $755, or the height as 7inches. Keep only the numeric part, and include the unitName as part of the column title, or the "metadata" of the attribute.
* Make sure all columns are encoded with the same unit. If part of the data is in milligrams and the other part in grams, make sure that all values have the same unit.

Dates
* Make sure all representations are consistent. If one columns in "May 2015", do not have columns like "2014", "2015-07", "07-2015", etc. 
* Use numbers instead of strings. Parsing "05" as month is easier than parsing "May", and arguably more error prone.

# Dealing with Scale

* Filter to recent time
Is your data collected over time? If so, will focusing on the most recent data records help you with analysis, at least begin understanding the current state of your data? Then, you are lucky, you can sort and filter your data based on the date field.

*

# Licensing

http://pantonprinciples.org/

http://opendefinition.org/

http://opendefinition.org/licenses/#Data

Give proper attributes.