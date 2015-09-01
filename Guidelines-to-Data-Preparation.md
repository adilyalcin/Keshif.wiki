# Keep it:
* Simple.
* Readable.
* Small (compact).
* Consistent.

# Formatting

Numeric Data 
* Remove the unit-names from the columns. If you list price of cellphones, do not encode price as $755, or the height as 7inches. Keep only the numeric part, and include the unitName as part of the column title, or the "metadata" of the attribute.
* Make sure all columns are encoded with the same unit. If part of the data is in milligrams and the other part in grams, make sure that all values have the same unit.

Dates
* Make sure all representations are consistent. If one columns in "May 2015", do not have columns like "2014", "2015-07", "07-2015", etc. 
* Use numbers instead of strings. Parsing "05" as month is easier than parsing "May", and arguably more error prone.

# Using Spreadsheets

* Make sure the first header includes the column (attribute) name.
* First 1-2 rows should be unique identifiers per record, if any.
* You can "fix" the topmost and leftmost columns, so that when you scroll in the spreadsheet, you always see the attribute name and record identifier.

# Data File

* You have a small to moderate size file? Use Google Sheets.

# Missing Values

- If you have to encode missing value, leave the field empty, or if you have to differentiate "meaning" of missing from incomplete, do simple, consistent coding, such as using "NA" to show empty fields.

# Aim for compactness

* If you can generate one attribute from another, remove the longer attribute. For example, if each record has an integer id (43), and a url (www.example.com/record/1), remove the URL. You can generate it from the existing column easily (using a simple formula).
* Ideally, if you want to store such relations, dataset should encode such formulas, and do not store values explicitly.

# Dealing with Scale

* Filter to recent time
Is your data collected over time? If so, will focusing on the most recent data records help you with analysis, at least begin understanding the current state of your data? Then, you are lucky, you can sort and filter your data based on the date field.

*

# Licensing

http://pantonprinciples.org/

http://opendefinition.org/

http://opendefinition.org/licenses/#Data

Give proper attributes.

## Other Resources
* http://www.clean-sheet.org/
* https://spreadsheetmanifesto.wordpress.com/manifesto/