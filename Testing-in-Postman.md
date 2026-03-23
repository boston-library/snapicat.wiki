When constructing your Snapicat queries, it can be useful to test that API call on individual items. Because Snapicat only returns the first record according to which "order by" you choose as the "match", it can also be useful to see all the records returned for any API call.

An easy and free way to test individual calls is using the API platform Postman. You can use Postman in-browser or as a desktop application, depending on your needs and the preferences of your IT department. I use in-browser so will be walking through that setup.

## Setup

1. Go to [www.postman.com](www.postman.com) and make a free account if you don't already have one
2. In your workspace, make a new Collection. This will be under the "Items" tab, which looks like a box icon in the left sidebar
3. Click the plus sign and select "Collection" -- I have mine named "WorldCat Metadata API Testing"

  <img width="793" height="397" alt="PostmanBlankCollection" src="https://github.com/user-attachments/assets/5430626e-7b94-4800-92af-b98d4520f84d" />

4. We have some variables to set up to make our lives easier. These are values that we will want used across the different requests. Some variables you might only want available in individual requests, however. To start, let's set up a variable called `base_url` with the value `https://metadata.api.oclc.org`. Just click the Variables tab when you're on your Collection's overview page, and enter your variable and value pair.
5. Set up the first Request, which will be the request that authorizes access to the API and grants us our token. In the left sidebar, click "Add Request"
6. Change `GET` to `POST`
7. Type `https://oauth.oclc.org/token?` as the URL
8. In Query Params, add the key grant_type with the value client_credentials, and the key scope with the value WorldCatMetadataAPI

  <img width="913" height="347" alt="PostmanPOSTauth" src="https://github.com/user-attachments/assets/b6c4d443-4978-4bcb-995d-f025984ef418" />

9. Click the Authorization tab. Change Auth Type to Basic Auth. Enter your Client ID for Username and your Client Secret for Password.
10.  Highlight the Username, right click, and select "Set as Variable". Click "Set as new variable". Name the variable client_id and select the Global scope. This means that this variable will be accessible in any other collections you make, but it also means you can mark the variable as "sensitive". If you are using the desktop app, I would suggest adding both Client ID and Client Secret to your Local Vault.
11. Repeat the process with your Client Secret, naming that variable client_secret. Because it was in a password field, that variable will automatically be marked as sensitive data. Again, if possible, it is better to use the desktop app so that you can use the Local Vault instead. Both username and password should now be variables referenced through double curly brackets.

  <img width="925" height="563" alt="PostmanPOSTauthvariables" src="https://github.com/user-attachments/assets/1ee9c673-9dbc-4256-a6ee-fd2260aafba1" />

12. Click the Scripts tab. In Post-response, paste the following:

  ```javascript
  let jsonData = pm.response.json();
  let token = JSON.stringify(jsonData.access_token).replace(/["]/g,"");
  pm.collectionVariables.set("access_token", token);
  ```
  
  This will make a collection variable of your access token, which you can use in other requests.

13. Finally, save the request and rename it, something like "authorization"
14. **Whenever you need to generate your access token, you will need to return to this request and click Send!**
15. In the left sidebar, next to the collection name, click the plus sign to make a new request
16. Leave this as `GET` and type `{{base_url}}/worldcat/search/brief-bibs?` into the URL
17. In Params, click Bulk Edit and enter the following:
  ```
  q:<string>
  //deweyNumber:<string>
  //datePublished:<string>
  //heldByGroup:<string>
  //heldBy:<string>
  //heldBySymbol:<string>
  //heldByInstitutionID:<integer>,<integer>,<integer>,<integer>,<integer>
  //inLanguage:<string>
  inCatalogLanguage:eng
  //materialType:<string>
  //catalogSource:<string>
  //itemType:<string>
  //itemSubType:<string>
  //retentionCommitments:<boolean>
  //spProgram:<string>
  //genre:<string>
  //topic:<string>
  //subtopic:<string>
  //audience:<string>
  //content:<string>
  //openAccess:<boolean>
  //peerReviewed:<boolean>
  //facets:<string>
  //groupRelatedEditions:false
  //groupVariantRecords:false
  //preferredLanguage:<string>
  //showHoldingsIndicators:<boolean>
  //lat:<double>
  //lon:<double>
  //distance:<integer>
  //unit:M
  orderBy:bestMatch
  //offset:0
  //limit:10
  ```
  These are our query parameters! When you click Key-Value Edit, it will have populated all your possible query parameters. For the most part, you will be editing the `q` parameter, which is where you enter things like `ti:House of leaves`, etc.

18. In the Authorization tab, change Auth Type to Bearer Token, and enter `{{access_token}}` in Token
19. Click Save and rename the request to something like "brief bibs"

## Testing Queries

1. In your POST request, click Send
2. In your GET request, change your `q` parameter value to the query you want to test. Uncheck/change other parameters as needed, such as inCatalogLanguage or itemSubType. Make sure you at minimum have orderBy unchecked. The default is bestMatch, so you can either leave it at that or change it to another value if you want to test a different sort.
3. Click Send. You should now see the response in JSON format, which will tell you information like how many records matched, as well as show you the brief bib information for those records.

When doing the same search in Snapicat, the "match" that is returned for your query is the first record in the results!

Testing queries in Postman is great in particular for exploring how itemType and itemSubType work, as well as how the bibliographic indexes do or do not function the same as they are expected to in WorldShare/WorldCat Discovery.

## Other Requests

The reason I have base_url set up is so I can easily set up other requests, such as my GET retrieve bib request:

1. In your GET brief bibs request, go to the Scripts tab and paste the following in Post-response:

  ```javascript
  let jsonData = pm.response.json();
  let oclcNumber = JSON.stringify(jsonData.briefRecords[0].oclcNumber).replace(/[""]/g, "");
  pm.collectionVariables.set("oclcNumber", oclcNumber);
  ```

2. Create a new GET request with the URL `{{base_url}}/worldcat/manage/bibs/{{oclcNumber}}`
3. In the Authorization tab, change Auth Type to Bearer Token and use your `{{access_token}}` variable
4. In the Headers tab, type `Accept` as your key and `application/marc` as the value for MARC records or `application/marcxml+xml` for MARCXML
5. Save and rename something like 'retrieve bibs'.

After you authorize in your POST request and test a query with your GET brief bibs request, you can retrieve the full record of the first result, which is the same data you would download from Snapicat. To save to a physical file, after clicking Send to run the query, click the three dots menu next to "Save Response" (which is in the top right corner of the response section) and click "Save Response to File".
