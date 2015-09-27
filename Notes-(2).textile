* Working with time data:

Keshif requires that the time facet gets "time" objects. So, if your data source is not formatted correctly, it can return integer (as year), or string. 

- Google spreadsheet: Format column as a time object in your sheet (or use timeItemMap function for conversion).
- csv: Use moment library to convert string into an appropriate date object, specified under timeItemMap property.

* How do you define functions that take data parameters? Let's take a look at this example function:

@itemMapFunc : function(spill){ return spill.data[spillsCol.Size]; }@

Parameter _spill_ holds a primary item, and related data is stored in data property as an array (spill.data[]). The next question is how to know the integer index of a column easily? spillsCol is a custom variable set by the user to kshf.dt_ColNames.Spills. kshf.dt_ColNames.'tableName' maps column names to column index (as can be used in a data property). In the case above 'Size' is the name of the column we want to access, and spill.data[spillsCol.Size] returns the relevant data.

* If you need better date object support for your data/display, you can include moment library (not required by keshif by default)
@<script type="text/javascript" src="moment.min.js" charset="utf-8"></script>@


<a name="howtocallback"></a>

* You can use various page callback methods depending on the frameworks you use.
## lean: define body onLoad event.
## jquery: $(document).ready(loadChart);
## Google: google.setOnLoadCallback(loadChart);
