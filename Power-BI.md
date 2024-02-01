## Export data from a visual using the API
Power BI allows you to export data from your visuals in CSV format.
Exporting data in CSV lets you visualize your graphic's information in Excel, or share it easily with others.
You can [export data with Power BI Service](), or through the Export Data API.

### Export Data API
Use the `exportData` method on a [VisualDescriptor](https://learn.microsoft.com/en-us/javascript/api/powerbi/powerbi-client/visualdescriptor.visualdescriptor) object to get visual data in CSV format.

This method uses the following parameters:
- [`exportDataType`](https://learn.microsoft.com/en-us/javascript/api/powerbi/powerbi-models/exportdatatype) (Optional): Defines the export type to do: "summarized" or "underlying".
   * `Summarized`: Select this option if you want to export the data summary (without underlying details).
   * `Underlying`: Select this option if you want to export the data and the underlying details.
- [`rows`](): Number of rows to return, if available.

### Example
To export from a visual the first 100 rows of summarized data:

```js
// Export visual data
visual.exportData(models.ExportDataType.Summarized, 100)
  .then(function (data) {
    Log.log(data);
   })
  .catch(function (errors) { 
    Log.log(errors);
   });
```

### Considerations and limitations
- You can export up to 30,000 rows.
- Export using `Underlying` will not work if:
   * The data source uses an _Analysis Services_ live connection.
   * The version is older than 2016.
   * The tables in the model have a unique key.
   * The _Show items with no data_ option is enabled for the visualization.
- If the visualization is filtered, the exported data will also be filtered.
- If using `DirectQuery` you can export up to 16 MB. Exports that exceed that limit may decrease the number of rows exported. Multiple columns, data that is difficult to compress, and other factors, increase file sizes.
- Power BI only supports exports on visuals that use basic aggregates. Export is not available on visuals using _Model_ or _Report Measures_.
- _Custom_ and _R visuals_ are not supported.
- _Export data_ feature can be disabled only by Power BI admins.
- Concurrent `exportData` requests from the same session are not supported.