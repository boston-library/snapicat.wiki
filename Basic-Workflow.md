1. Prepare spreadsheet data by renaming columns after WorldCat Bibliographic Indexes, and prepending an exclamation point for any non-search data you want retained (such as barcodes). For example: “ti” for title, “!barcodes” for barcodes. Do not supply punctuation such as “:” or “=” in these index names. Just the alphanumeric characters of each index.
2. Reformat/clean spreadsheet data according to which indexes you want to search. For example, changing all “yr” dates to YYYY and replacing “u” with “0”.
3. Close file(s).
4. Go to your Snapicat URL
5. Log in using your credentials.
6. Click “Choose File” or drag and drop your file to upload to the tool.
7. Click the box on the top left of your table to select all records, or click to select individual records as appropriate for your search.
8. In the “Search Records” section of the tool, construct your query using standard Connexion command line syntax in this sequence:
    
    Column values linked with AND. Column titles in your spreadsheet, followed by a colon and paired curly brackets, and connected with AND. For example, “ti:{} AND yr:{} AND pb:{}”
    
    Additional static qualifiers linked with AND. Bibliographic indexes you are supplying manually, for example, “AND dx:rda”, “ll:eng”, “cs=BRL”, or even “AND (cs=dlc OR lv:b)”

    Additional static qualifiers linked with NOT. For example, “NOT mt:ser” or “NOT p3:volumes”

    Query parameters, which begin with an ampersand (&) and use an equal sign. For example, “&itemSubType=book-printbook&inCatalogLanguage=eng”, which is equivalent to “AND ll:eng NOT mt:mic NOT mt:elc” but not identical

    An example query for searching on-order ISBNS might look like:

    `bn:{} AND (cs=dlc OR lv:b) NOT p3:volumes&itemSubType=book-printbook&inCatalogLanguage=eng`

9. Click “Search Records”.
10. Compare returned data to provided spreadsheet data, as necessary. You can toggle to view only rows with a matched OCLC record. Uncheck any rows which you think matched falsely. No need to worry about unchecking rows without matches.
11. Click “Process Selected” to send matched rows to the “Processed” page.
12. Change and iterate your search over the remaining records, as desired.
13. In the “Processed” page, click “Download Excel” to export a spreadsheet of your data and brief bibliographic metadata of the matched record. 
14. If you do not have many records, you can download MARC records here by clicking “Generate MARC”. Otherwise, use the OCLC numbers to download in bulk through Connexion or MarcEdit.
15. Follow the specified workflow for your project/task to work with matched data.
