## Uploading data

Make sure your data is saved in .xlxs format. If your file has more than one spreadsheet tab, make sure the data you want to search is in the first tab.

Upload your data to Snapicat by either dragging/dropping or clicking "Choose File" from the initial "Upload Catalog Data" screen.

<img width="725" height="325" alt="SnapicatUpload" src="https://github.com/user-attachments/assets/0a120303-01ea-4709-bee4-c44a72cab69d" />

Select all rows of data to search by checking the box at the top left of the uploaded data. You can also manually select rows to search by checking those individual boxes or by clicking "Select Current Page" to only check the boxes on the current page.

## Constructing queries

In "Search Records", you will type your query using the OCLC WorldShare/WorldCat Discovery bibliographic indexes in much the same way you would construct a Connexion command line search. **IMPORTANT: when using the OCLC documentation, clicking on an index will show you the information for all forms of the index. Make sure you look at the instructions specific to WorldShare/WorldCat Discovery.**

Your constructed query should follow this syntax:

1. Column values linked with AND. These are the column titles in your spreadsheet, followed by a colon and paired curly brackets. For example, ti:{} AND yr:{} AND pb:{}
2. Additional static qualifiers linked with AND. These will be other bibliographic indexes which you want applied to all searches but which are not in your sheet. For example, AND (cs=dlc OR lv:b)
3. Additional static qualifiers linked with NOT. For example, NOT p3:volumes
4. Query parameters, which begin with an ampersand (&) and use an equal sign. It is crucial that there are no spaces before or after the ampersands! For example, &itemSubType=book-printbook&inCatalogLanguage=eng

An example query for searching on-order ISBNs but filtering out low-quality records might look like:

`bn:{} AND (cs=dlc OR lv:b) NOT p3:volumes&itemSubType=book-printbook&inCatalogLanguage=eng`

As you construct your query, the API call preview under the input box will update using the values from the first row of uploaded selected data.

<img width="713" height="236" alt="SnapicatQueryPreview" src="https://github.com/user-attachments/assets/b109a5ae-cab9-433a-8932-d03d75d0d8aa" />

## Processing matches

Click "Search Records" to run the API call on every row of selected data. Snapicat will automatically search large files in batches. When the search is complete, a dialog will pop up showing you the number of successful searches in green and the number of unsuccessful searches in red.

If a searched index maps to data which exists in the WorldCat Metadata API's brief record, then that column will be returned to the right of your original data. Otherwise, all brief record data will be returned at the end of your original spreadsheet data.

Compare returned data to your spreadsheet data, as necessary. You can toggle to view only rows with a matched OCLC record by toggling the "All Rows" switch to "Rows with valid oclc_number or no error records". Uncheck any rows which you think matched falsely. No need to worry about unchecking rows without matches.

To send matched rows to the "Processed" tab, where iterated searches will not run on them, and where you can download MARC records, you can either click "Process Selected" to process all checked rows with matches, or you can click "Process Current Page" to only process checked rows with matches on the current page, depending on your preferred workflow.

## Iterating searches

Depending on your workflow, you will likely have many rows which either did not make a match during your first search or did not meet your standards for a match and thus were unchecked and unprocessed.

After sending matches to the Processed tab, you can now iterate your search on the leftover rows. If you searched title, year, place of publication, and publisher all at once, try removing publisher and/or place of publication. Sometimes, a cataloger elsewhere made a mistake in a record or transcribed data differently than you or your staff would. If you are working with rare books, you might have an item with more information than the original cataloger had.

Under certain circumstances, you can remove the item type and/or language of cataloging limiters. Make sure you do this after you are done processing and exporting your results so that they are kept separate.
