## Exporting Options

Once matched rows are sent to the Processed tab, you have three options for exporting data:

1. You can "Download Excel", which will download and Excel spreadsheet of the Processed Records table. This data includes all of your original uploaded data for those rows, plus the brief record data from the WorldCat Metadata API.
2. You can "Generate MARC", which will download a .mrc file of the OCLC records. Note that this could time out and fail if the file size is larger. Also note that, if multiple rows match the same OCLC record, that record will download as many times as it appears. You may need to deduplicate using a tool like MarcEdit.
3. You can "Generate XML", which will download the OCLC records as MARCXML.

## Working with Exported Data

Depending on your goals, there are several things you can now do with the exported data.
For example, you might do extra quality control by comparing the data in your original columns, such as the yr column, to data retrieved by the API, such as “machineReadableDate”.

Your spreadsheet data might include identifiers such as barcodes, call numbers, or even bibliographic control numbers from your ILS. To merge any spreadsheet data into downloaded records, an example workflow could look like the following:
* Prepend “(OCoLC)” to all OCLC numbers in the sheet. You can do this by creating a new column and using the =CONCAT formula.
* Use the Delimited Text Translator tool in MarcEdit to change the data into brief bibliographic records. It might be useful to remove all columns you don’t need and then rename the remaining columns to things like 035$a, ‘001, 999$a, etc.
* In the downloaded OCLC records, delete any fields necessary for your workflow.
* Merge the brief records into the OCLC records, using the 035$a as the record identifier.

