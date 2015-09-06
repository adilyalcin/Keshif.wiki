### Data Sources
You can load data to Keshif from :
* Google Sheets
* Text File
 * On Google Drive
 * On Dropbox
 * Local file / your webserver

### Text File Types
Keshif can be used with the following file types:
* CSV / TSV (comma / tab separated values)
* JSON
* XML (See Custom Data Loading)
* + Any file type that you can load and parse in JavaScript

**Hint:** The dataset explorer at the [frontpage](http://www.keshif.me) indexes demos by file type and resource. Filter by *data source* to find example source code on how to apply a specific file loading approach.

**Note:** You cannot currently use multiple file types in a browser unless you use a custom data loading function.

### Usage Options

To load data to keshif, you can 

1.  Use the API to create a keshif browser, or 
2.  Use the experimental [browser authoring webpage](http://www.keshif.me/demo/YourData).

# Using the API

Each browser specification object must have a "source" key, which describes the browser data.

## Using Google Sheet

Include the following script in your html page:
```html
<script type="text/javascript" src="http://www.google.com/jsapi"></script>
```

<a name="gdocId" href="#gdocId">#</a> <b>gdocId</b>

**String** - ID of your google document.

***Access control:***
Set share setting of your document to whoever you want to allow access (read) to your data on the webpage. You can make your spreadsheet public, or you can only share it with a specific group of people.

[Developer info](https://developers.google.com/chart/interactive/docs/spreadsheets)

## File Loading

Each data table is expected to be in a separate file. 
The full file path & names are generated using dirPath+sheetName+"."+fileType.

<a name="dirPath" href="#dirPath">#</a> <b>dirPath</b>

**String** - Name of the directory which stores the sheet files.


<a name="fileType" href="#fileType">#</a> <b>fileType</b>

**String** - File extension/type.

Currently supported data types are 'csv' (comma separated file), 'tsv' (tab separated file), and 'json'.

### Loading CSV / TSV files

The first row (line) must only include column names / headers.

Include the papaparse JavaScript library in your html page. For example,:
```html
<script type="text/javascript" src="../js/papaparse.min.js" charset="utf-8"></script>
```
PapaParse is included under keshif/js/ directory.

### Loading JSON files

If you want to use automated JSON loading, the source file should be an array at the top level, with a list of objects, each describing a record in your database. For example:

```javascript
[ {name:'Joe', age:23} , {name:'Mary', age:25} , {name:'Nick', age:27} , (...) ]
```

## Custom Data Loading

Data source description object is composed of main source parameters (google doc,text file or memory), and an array of data sheet descriptions.

h3. Sheet Parameters


#### sdsd

Sheets are described as an array under *tables* property. First sheet is always expected to hold primary data (shown/filtered on the list). Following parameters are supported:

+Default+: Goggle Spreadsheets only - If no sheet info is provided, we load first sheet (with id=0) into the table called "Sheet_0".

- +name+ := 
*String* sheet name. If using google spreadhseet, it is the sheet name shown on bottom. If using text files, it is the file name without extension.
=:

- +data+ := 
*2D array* which includes your data table *for loading data from memory*. The first row includes column header names. Structure is similar to a csv file, but with a 2D javascript array format. =:

- +id+ := 
*String* column name that holds the unique id for each row in the data tables. If you don't want to/cannot update spreadsheet to the default column name, insert the column header name here. 
+Default+: @id@
=:

- +tableName+ := 
*String* table name which the data sheet is loaded to. If you need to use the same data table for multiple charts (for example, have two filters based on teams (baseball dataset)), you need to specify the same source twice using different tableName's. You should then link catTableName of charts with this custom tableNames. 
+Default+: The same as name parameter for sheet. 
=:

- +query+ := 
*String* query (_Google Spreadheet only_) as documented on "this page":https://developers.google.com/chart/interactive/docs/querylanguage. 
+Example+: "select A,B,D". =:

- +range+ :=
_string - Optional, Google Spreadheet only_
You can get a subset of the dataset using this parameter. Example: "A1:S100"
The range (including header row) that you want to retrieve from the data sheet. =: