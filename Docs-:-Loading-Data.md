### Data Sources
You can load data to Keshif from :
* Google Sheets
* Text File
 * On Google Drive
 * On Dropbox
 * File on your (local/public) webserver

### Text File Types
Keshif can be used with the following data file types:
* CSV / TSV
* JSON
* XML (See [Custom Data Loading](#custom-data-loading))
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

If you are using a Google Sheet as data source, include the following script in your html page:
```html
<script type="text/javascript" src="http://www.google.com/jsapi"></script>
```

**API Parameters:**

<a name="gdocId" href="#gdocId">#</a> <b>gdocId</b>

**String** - ID of your google document.

***Access control:***
Set share setting of your document to whoever you want to allow access (read) to your data on the webpage. You can make your spreadsheet public, or you can only share it with a specific group of people.

[Developer info](https://developers.google.com/chart/interactive/docs/spreadsheets)

## File Loading

Each data table is expected to be in a separate file. 
The full file url is generated using dirPath + table name + "." + fileType.

<a name="dirPath" href="#dirPath">#</a> <b>dirPath</b>

**String** - The directory path which stores the sheet files.

<a name="fileType" href="#fileType">#</a> <b>fileType</b>

**String** - File extension/type. Currently supported data types are 'csv' (comma separated file), 'tsv' (tab separated file), and 'json'.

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

To define your own function to load/parse your own data, use *callback* key.

<a name="callback" href="#callback">#</a> <b>callback</b>

**Function** - Callback function for data source. The first parameter is a pointer to browser object.

You can use ajax to load data files, and parse them to keshif tables.

Through this function, you can load custom JSON / XML files. For examples, please see existing demos.

## Specifying data tables

Data tables are described using **tables** key in your **source** object. The **tables** can be a single table description, or an array of multiple descriptions. 

If you only specify a string as data description, it is used as the **[table name](#name)** parameter.

If an array with multiple descriptions, the first table is expected to hold primary data (shown/filtered on the list). The rest of the tables can be used to look-up / link to information in other tables.

<a name="name" href="#name">#</a> <b>name</b>

**String** - Table name. If using Google Sheet, it is the sheet name shown on bottom. If using text files, it is the file name without extension.

<a name="id" href="#id">#</a> <b>id</b>

**String** - The column name that holds the unique id for each record in the table. Default is 'id'. If your table has a unique descriptor under a different column name, specify the column name here.

<a name="query" href="#query">#</a> <b>query</b>

**String** Query. Google Sheet only, as documented on [Google Sheet query language](https://developers.google.com/chart/interactive/docs/querylanguage). Example: "select A,B,D".
