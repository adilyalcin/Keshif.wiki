Data source description object is composed of main source parameters (gdoc,text file or memory), and an array of data sheet descriptions.

h3. Google Spreadsheet Parameters

Basic information about accessing Google Spreadsheets is available "here":https://developers.google.com/chart/interactive/docs/spreadsheets .

- gdocId :=
_string_ - The id of your google document. =:

You also need to include the following script in your page to be able to load data from google spreadhsheets:
@<script type="text/javascript" src="http://www.google.com/jsapi"></script>@

*Access control:* Set share setting of your document to whoever you want to allow access (read) to your data on the webpage. You can make your spreadsheet public, or you can only share it with a specific group of people.

h3. Text File Parameters

Each data sheet is expected to be in separate files. The full file path & names are generated using dirPath+sheetName+"."+fileType.

- dirPath := _string_ - The directory which stores the files.
- fileType:= 
_string_ - Only 'csv' is supported for now. The first row (line) must only include column names / headers.  =:

h3. Data Sheet Parameters

Sheets are described as an array. First sheet is always expected to hold primary data (shown/filtered on the list). Following parameters are supported:

- name := 
_string_ - Sheet name. If using google spreadhseet, it is the sheet name shown on bottom. If using text files, it is the file name without extension. =:

- data := 
_string - Optional_ - *Loading data from memory*. The 2D array which includes your data table. The first row includes column header names. Structure is similar to a csv file, but with a 2D javascript array format. =:

- id := 
_string - Optional_ - By default, the column that holds the unique id for each row in the data tables is assumed to be named 'id'. If it is names something else (ie. studentid), and you don't want to/cannot update spreadsheet, insert the column header name here. =:

- tableName := 
_string - Optional_ The table name which this sheet is loaded to. By default, it is the same as name parameter for sheet. If you need to use the same data table for multiple charts (for example, have two filters based on teams (baseball dataset)), you need to specify the same source twice using different tableName's. You should then link catTableName of charts with this custom tableNames. =:

- query := 
_string - Optional, Google Spreadheet only_
The query string as accepted by google. Example: "select A,B,D". The documentation is on "this page":https://developers.google.com/chart/interactive/docs/querylanguage. =:

- range :=
_string - Optional, Google Spreadheet only_
You can get a subset of the dataset using this parameter. Example: "A1:S100"
The range (including header row) that you want to retrieve from the data sheet. =:
