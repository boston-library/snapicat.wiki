## Newline characters in MARC export
When exporting MARC21, Snapicat separates records using the ```\n``` character. MarcEdit has no trouble opening a file where records are separated like this. However, our ILS Polaris cannot read past this character.

If you encounter issues importing records into your system directly from Snapicat, try opening the file with MarcEdit and recompiling to MARC.

## Semicolons in data
If any of your data has a semicolon in it, the API will stop processing your query in the row once it hits the semicolon. If you notice wildly inaccurate repeated results for a row, make sure it has no semicolons or other characters which might "break" a URL.