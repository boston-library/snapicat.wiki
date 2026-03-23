## Uploading data

Make sure your data is saved in .xlxs format. If your file has more than one spreadsheet tab, make sure the data you want to search is in the first tab.

Upload your data to Snapicat by either dragging/dropping or clicking "Choose File" from the initial "Upload Catalog Data" screen.

<img width="725" height="325" alt="SnapicatUpload" src="https://github.com/user-attachments/assets/0a120303-01ea-4709-bee4-c44a72cab69d" />

Select all rows of data to search by checking the box at the top left of the uploaded data. You can also manually select rows to search by checking those individual boxes or by clicking "Select Current Page" to only check the boxes on the current page.

## Constructing queries

A standard call to the metadata API looks like this:

`https://metadata.api.oclc.org/worldcat/search/brief-bibs?q=bn:9780062240194 AND (cs=dlc OR lv:b)&itemSubType=book-printbook&inCatalogLanguage=eng`

So let’s break down each part of this query.

`https://metadata.api.oclc.org/worldcat/search/brief-bibs?` is the type of query we are asking of the Metadata API, searching brief bibliographic records in this example.

`q=bn:9780062240194 AND (cs=dlc OR lv:b)` is our main search query (think q for query!). `q=` is the first query parameter of this API call. This search query is searching for the ISBN using the bn index. Using Boolean logic, it is also asking that records either be from the Library of Congress using the cs index, or that their encoding level be “blank”, or the fullest level. The tool will always supply the first part of the call `https://metadata.api.oclc.org/worldcat/search/brief-bibs?q=`. You will be scripting the rest of the query.

`&itemSubType=book-printbook` is saying that not only do we only want to limit our results to books, but also that those books must be print, not electronic or microform. This query parameter is introduced with an ampersand, as is every query parameter that comes after the q query parameter. You could also approximate this parameter with `NOT mt:mic NOT mt:elc` in the q parameter.

`&inCatalogLanguage=eng` limits our results to records cataloged by English-speaking libraries, regardless of the language of the item itself. You could recreate this parameter with `AND ll:eng`

When using the tool, you would construct this query by typing everything after `q=` in the Search Box. When you want to reference a column in your spreadsheet, you use curly brackets. For the above example, to search a column of ISBNs, you would type `bn:{}` in the Search Box. This tells the tool to look for a column named bn in your data and plug each row of the column into the query one by one.

Some data, like `(cs=dlc OR lv:b)` do not need to be present in your spreadsheet. You can type them directly into the search box and have them run for every line of data. You could, for example, add `AND dx:rda` to the search box to limit results to RDA records.

You also directly type other query parameters, like `&inCatalogLanguage=eng`, into the Search Box.

If searching the above example, your query string would be:

`bn:{} AND (cs=dlc OR lv:b)&itemSubType=book-printbook&inCatalogLanguage=eng`

When constructing your query, follow these best practices:
* Start with any spreadsheet data, such as `bn:{}`, connected by the Boolean operator AND
* Next, include any manually entered indexes connected by the Boolean operator AND, such as `AND dx:rda`
* Next, include any manually entered indexes connected by the Boolean operator OR within parentheses, connected to the rest of the query by AND, such as `AND (cs=dlc OR lv:b)`
* Next, include any manually entered indexes which you wish to negate connected by the Boolean operator NOT, such as `NOT p3:volumes`
* Finally, add query parameters connected by an ampersand, such as `&inCatalogLanguage=eng`. NOTE THAT YOU CANNOT NEGATE QUERY PARAMETERS THE WAY YOU CAN NEGATE INDEXES. Also note that you cannot have spaces before or after the ampersand which starts a query parameter!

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
