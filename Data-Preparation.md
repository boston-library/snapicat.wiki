## Preparing data to search
Snapicat works best with clean, concise, accurate data. The longer a given value is, the more likely it is to prevent a match. During the data entry process, search data should be carefully formulated. If you are working with preexisting data, it should be thoroughly cleaned prior to ingest.

When preparing your data, each data point should be as succinct as possible:

* Authors should be entered by last name only

* Titles should be limited to approximately three to five words, omitting initial articles

* Places of production should include nothing more than geographic place names (i.e., "London," and not "Printed in London.")

* Publisher names should not include common terms for business entities (company, and co., inc., sons, LLC, etc.) Prefer publishers to be entered via a single word or name (Longmans, Houghton, Cadell, Arion, etc.)

* Year of publication for multi-volume sets or periodicals should comprise only the initial year of publication and not the range of dates. If a year is partially unknown, use a wildcard symbol (\*). So for an item printed in the 1870s, enter 187\*. You can also use a question mark. For any "u" in your year data, for example 19uu, replace the u's with zeros.

Use [OCLC WorldShare/WorldCat Discovery bibliographic indexes](https://help.oclc.org/Librarian_Toolbox/Searching_WorldCat_Indexes/Bibliographic_records/Bibliographic_record_indexes/Bibliographic_record_index_lists/Alphabetical_list_of_available_WorldShare_and_WorldCat_Discovery_bibliographic_record_indexes) (without colons or equal signs) for your column titles. Carrier data — that is, any data that is not being matched, but that will be needed to match existing bibliographic data — should be prefixed with an exclamation point. For example, your spreadsheet data columns might be: **ti, au, pl, yr, !barcode**