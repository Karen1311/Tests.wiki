## Export data from a visual using an API
Power BI allows you to export data from your visuals in CSV format.
Exporting data in CSV lets you visualize your graphic's information in Excel, or share it easily with others.
You can [export data with Power BI Service](), or through the Export Data API.

### Export Data API
Use `exportData` method on a [VisualDescriptor](https://learn.microsoft.com/en-us/javascript/api/powerbi/powerbi-client/visualdescriptor.visualdescriptor) object to get visual data.

This method uses the following parameters:
- `exportDataType` (Optional): Defines the export type to do: "summarized" or "underlying".
   * `Underlying`: Select this option if you want to export your data with the underlying details.
   * `Summarized`: Select this option if you want to export the data summary (without underlying details).
- `rows`: Number of rows to return, if available.

#### Example
To export the first 100 rows of summarized data:

```js
// Exports visual data
visual.exportData(models.ExportDataType.Summarized, 100)
.then(function (data) {
Log.log(data); })
.catch(function (errors) { 
Log.log(errors); });
```

### Limitations and considerations
• The maximum number of rows that can be exported using API to .csv is 30,000.
• Export using Underlying data will not work if the data source is an Analysis Services live connection and the version is older than 2016 and the tables in the model do not have a unique key.
• Export using Underlying data will not work if the Show items with no data option is enabled for the visualization being exported.
• If you have applied filters to the visualization, the exported data will export as filtered.
• When using DirectQuery, the maximum amount of data that can be exported is 16 MB. This may result in exporting less than the maximum number of rows, especially if there are many columns, data that is difficult to compress, and other factors that increase file size and decrease number of rows exported.
• Power BI only supports export in visuals that use basic aggregates. Export is not available for visuals using model or report measures.
• Custom visuals, and R visuals, are not currently supported.
• Power BI admins have the ability to disable the export of data.
• Concurrent export data requests from the same session are not supported. Multiple requests should be run synchronously.