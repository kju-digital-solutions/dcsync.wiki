==Plugin Interface==

===function getLastSync===
Syntax: getLastSync( callback )

calls callback with <nowiki><</nowiki>date<nowiki>></nowiki> of last sync

===function getDocumentCount===
Syntax: getDocumentCount(String <font color="#6A3E3E">path, callback</font>)

retrieves the number of documents in a given path

calls callback with <nowiki>{</nowiki> count: <nowiki><</nowiki>int<nowiki>></nowiki>, unsynced: <nowiki><</nowiki>int<nowiki>></nowiki> <nowiki>}</nowiki>

{|border="0" cellspacing="2" width="100%"
|count
|Total number of stored Documents in given path

|-
|unsynced
|number of unsynced Documents in given path

|}

===function newDocument===
Syntax: newDocument( callback )

<font color="#7F0055">'''returns a new unique (random) Content Id (cid) in the following format:'''</font>

<font color="#808080">E621E1F8-C36C-495A-93FC-0C247A3E6E5F</font><font color="#414141">.</font>

calls callback with <nowiki><</nowiki>string<nowiki>></nowiki> cid

===function saveDocument===
Syntax: saveDocument (cid, path, document, files, upload, callback )

Saves a document to local storage,<br>creates  a new document or overwrites an existing one (depending on whether cid was obtained with newDocument or searchDocuments()

{|border="0" cellspacing="2" width="100%"
|cid
|<nowiki><</nowiki>string<nowiki>></nowiki> cid of Document (see newDocument())

|-
|path
|<nowiki><</nowiki>string<nowiki>></nowiki> path of Document,

|-
|document
|<nowiki><</nowiki>object<nowiki>></nowiki> document as,

|-
|files
|<nowiki><</nowiki>string<nowiki>></nowiki> comma separated list of relative (to apps file root) filenames/paths

|-
|upload
|<nowiki><</nowiki>bool<nowiki>></nowiki> true, if Document/Files shall be uploaded

|-
|callback 
|<nowiki><</nowiki>function()<nowiki>></nowiki> callback when saved

|}

<font color="#6A3E3E">Note that this function does not automatically trigger a upload/sync.

</font>

===function performSync===
Syntax: performSync()

triggers a sync

===function initialize===
Syntax: initialize( options, callback )

Options has the following fields:

{|border="0" cellspacing="2" width="100%"
|url 
|<nowiki><</nowiki>string<nowiki>></nowiki> Base Url of DataCollector API <br>(f.ex: [https://media.kju.at/DC2 https://media.kju.at/DC2] )

|-
|locale
|<nowiki><</nowiki>string<nowiki>></nowiki> ISO 639-1 and ISO-3166 locale override (ie.: <nowiki>'</nowiki>de-AT<nowiki>'</nowiki>). Default shall be the devices locale

|-
|interval
|<nowiki><</nowiki>int<nowiki>></nowiki>  desired sync interval in minutes. <br>Default shall be daily (1440)

|-
|insistOnBackground
|<nowiki><</nowiki>bool<nowiki>></nowiki> if true, initialize shall fail, if permissions do not allow background fetching

|-
|event_filter
|Array of in content/file change notification subscriptions by path.  Example: <br><nowiki>[{</nowiki> path:  <nowiki>'</nowiki>/co2tieferlegen/Sammelpass<nowiki>'}</nowiki>, <nowiki>{</nowiki> path:  <nowiki>'</nowiki>/Files/*<nowiki>'</nowiki>,   detailed:true  <nowiki>}</nowiki> <nowiki>]</nowiki>

|}

Whenever documents / files in the specified paths change during sync, they will be mentioned in the changes field of the onSyncCompleted callback.<br>Wildcards can be specified in path selectors. if "detailed" is omitted or set to false, the path selector will be mentioned only once in the onSyncCompleted callback regardless how many document/ files are changed during sync.

Permissions shall be checked and requested, as necessary.

onLoginRequired() : <nowiki>{</nowiki>username, password<nowiki>}</nowiki>

Callback to provide the sync module with credentials, if no  valid access token is present.

===function searchDocuments===
Syntax: searchDocuments (path, options, callback)

retrieves list of documents for a given path with filter options

{|border="0" cellspacing="2" width="100%"
|path
|colspan = "2"|<nowiki><</nowiki>string<nowiki>></nowiki> Path to look for documents

|-
|options
|colspan = "2"|<nowiki><</nowiki>object<nowiki>></nowiki> search options:

|-
|options.field
|<nowiki><</nowiki>string<nowiki>></nowiki> json field to search for<br>options.searchValue
|<nowiki><</nowiki>string<nowiki>></nowiki> text falue for json field

|-
|options.exactMatch
|colspan = "2"|<nowiki><</nowiki>bool<nowiki>></nowiki> if true, text has to match entire field value. Defaults to false

|-
|options.skipResults
|colspan = "2"|<nowiki><</nowiki>int<nowiki>></nowiki>skip n first results (used for paging) defaults to 0

|-
|options.maxResults
|colspan = "2"|<nowiki><</nowiki>int<nowiki>></nowiki>restrict number of returned documents to n defaults to 100

|-
|callback
|colspan = "2"|<nowiki><</nowiki>function( results: <nowiki><</nowiki>array of DCDocument<nowiki>></nowiki> )<nowiki>></nowiki> resulting callback function

|}

===event onSyncCompleted===
This event is called whenever a sync has fully completed.

Syntax: onSyncCompleted(changes, schedule_triggered)

{|border="0" cellspacing="2" width="100%"
|changes
|<nowiki><</nowiki>array<nowiki>></nowiki> of changedetails

|-
|changes<nowiki>[]</nowiki>.path
|<nowiki><</nowiki>string<nowiki>></nowiki> path selector of changeset or document/file<br>see initialize()

|-
|changes<nowiki>[]</nowiki>.add
|<nowiki><</nowiki>boolean<nowiki>></nowiki> true, if content was added

|-
|changes<nowiki>[]</nowiki>.delete
|<nowiki><</nowiki>boolean<nowiki>></nowiki> true, if content has been deleted

|-
|changes<nowiki>[]</nowiki>.change
|<nowiki><</nowiki>boolean<nowiki>></nowiki> true, if content has changed

|-
|schedule_triggered
|<nowiki><</nowiki>boolean<nowiki>></nowiki> true, if sync was triggered by schedule / bg-fetch.

|}

===event onSyncFailed===
This event is called whenever a sync has fully completed.

Syntax: onSyncFailed (errornumber, error)

{|border="0" cellspacing="2" width="100%"
|errornumber
|<nowiki><</nowiki>int<nowiki>></nowiki> number of error

|-
|error
|<nowiki><</nowiki>string<nowiki>></nowiki> detailed error description

|}