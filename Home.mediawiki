__TOC__

----

Titelblatt

----

==
Contents==

==DC Sync plugin functionality==

{|border="0" cellspacing="0" cellpadding = "0" width="100%"
|bgcolor = "#EEEEEE"|<font color="#800000"><nowiki><</nowiki>plugin </font><font color="#FF0000">name</font>=<font color="#0000FF">"DCSync" </font><font color="#FF0000">value</font>=<font color="#0000FF">"at.kju.phonegap.DCSync"</font><font color="#800000">/<nowiki>></nowiki></font><font color="#393318">

|}

</font>

A phonegap plugin is to be implemented for Android and iOS Apps, which provides a database for local storage with  content sync features via REST.

The plugin shall be implemented as a phonegap/cordova plugin and it has to be published via [https://www.npmjs.com/ npm] (node.js package manager). (See [https://cordova.apache.org/docs/en/4.0.0/plugin_ref/plugman.html plugman] for details).

The backend ("Datacollector") provides an interface (see "Datacollector api") to authenticate and sync bidirectionally. It uses JSON  content documents along with metadata such as id, timestamps, etc.  This data scturcture is called DCDocument (see below)

The plugin shall make use of a local database / storage like SQLite or lightweight document database/storage.

Specialities:

Upon first creation of the local datastructure, a random unique Device ID (called "duid")  shall be defined and stored persistently for later usage.

The last sync parameters must be stored locally to repeat and schedule a sync.<br>After a successful sync, the sync timestamp returned shall be stored along with the sync parameters.

<br>

Licenses

The project will be open source using the Apache License 2.0.

If other open source projects are used, the licenses must be reviewed together with kju.

==Datacollector - API:==
====Get Access Token<br>====

{|border="2" cellspacing="0" cellpadding="4" width="100%"
|bgcolor = "#000000"|'''Url:'''
|bgcolor = "#000000"|'''/accesstoken'''
|bgcolor = "#000000"|&nbsp;

|-
|'''Method:'''
|POST
|&nbsp;

|-
|'''Input-Parameter'''
|u
|Username

|-
|&nbsp;
|p
|Password

|-
|&nbsp;
|d
|Device ID (duid)

|-
|'''Return '''
|access_token
|Access token<br>used for subsequent calls<br>

|-
|'''Errors'''
|HTTP Status 401
|If credentials are wrong

|}

This method returns an access token for a given set of credentials (username, password)

This access token can be stored and used for subsequent sync calls.

It is long-living and shall be stored locally, but secure

====Sync<br>====

{|border="2" cellspacing="0" cellpadding="4" width="100%"
|bgcolor = "#000000"|'''Url:'''
|bgcolor = "#000000"|'''/sync'''
|bgcolor = "#000000"|&nbsp;

|-
|'''Method:'''
|POST
|&nbsp;

|-
|'''Input-ContentType'''
|Multipart/Formdata
|Only necessary, if files / documents are uploaded, otherwise form/urlencoded  or params as querystring parameters is ok

|-
|'''Input-Parameter'''
|t
|Access Token (from accesstoken call)

|-
|&nbsp;
|duid
|Device ID (random number)

|-
|&nbsp;
|v
|Version number of sync library<br>(shall be 1 in first release)

|-
|&nbsp;
|locale
|Devices locale in ISO 639-1 and ISO-3166 (f.ex: "en-US" or "de-AT")

|-
|&nbsp;
|params
|Additional params to restrict/select synced content. (see initialize Method)

|-
|&nbsp;
|upload_documents<br><br>
|Documents that are to be uploaded to the server in Json Format (see documents.json Format)<br>Can be omitted, if client has nothing to upload

|-
|&nbsp;
|file_1 …file_n
|Payload of files (numbered in same order as documents and their files field )

|-
|&nbsp;
|sync_timestamp
|Timestamp received from last /sync call

|-
|&nbsp;
|upload_only
|If set to "1", sync will only handle uploads, nothing will be synced back to client.

|-
|'''Return'''
|Gzip file 
|See below

|-
|'''Error'''
|HTTP Status 304<br><br>HTTP Status 401<br>HTTP Status 500
|Not modified: Nothing new has been synced and nothing was uploaded<br>Unauthorized (access token wrong),<br>Other error (see HTTP status line)

|}

Sync returns a GZipped File with the following structure:

sync.json<br>documents.json<br>files <br>
sync.json Format:

{|border="0" cellspacing="2" width="100%"
|upsync_error
|<nowiki><</nowiki>string<nowiki>></nowiki> Error in upsynced content or null, if upsync completed successfully

|-
|sync_timestamp
|<nowiki><</nowiki>string<nowiki>></nowiki> Timestamp of sync, to be given on next sync

|-
|sync_completed
|<nowiki><</nowiki>bool<nowiki>></nowiki> if false, subsequent requests shall be made from client including the syncTimestamp Value from above.

|}

documents.json Format:

This file contains a JSON array of type DCDocument like this:

<nowiki>{</nowiki>

<nowiki>[</nowiki>

<nowiki>{<</nowiki>DCDocument<nowiki>>}</nowiki>,

<nowiki>{<</nowiki>DCDocument<nowiki>>}</nowiki>,

…

<nowiki>]</nowiki>

<nowiki>}</nowiki>

A DCDocument has the following fields:

{|border="0" cellspacing="2" width="100%"
|document
|<nowiki><</nowiki>json<nowiki>></nowiki> Document content

|-
|files 
|<nowiki><</nowiki>string<nowiki>></nowiki> comma separated list of relative filenames/paths associated with this document

|-
|path 
|<nowiki><</nowiki>string<nowiki>></nowiki> Path (Container ID)  of form data

|-
|cid
|<nowiki><</nowiki>string<nowiki>></nowiki> Unique Content ID of document

|-
|creation_date
|<nowiki><</nowiki>long, unix time<nowiki>></nowiki> Date of first creation of this form entry

|-
|creator_duid
|<nowiki><</nowiki>string<nowiki>></nowiki> Device ID of Creator

|-
|modified_duid
|<nowiki><</nowiki>string<nowiki>></nowiki> Device ID of last modification

|-
|modified_user 
|<nowiki><</nowiki>string<nowiki>></nowiki> User id of last Modifier

|-
|modified_date
|<nowiki><</nowiki>long, unix time<nowiki>></nowiki> Date of last document modification by end user

|-
|server_modified 
|<nowiki><</nowiki>long, unix time<nowiki>></nowiki> Date of last server known document modification

|-
|deleted 
|<nowiki><</nowiki>bool<nowiki>></nowiki> true, if document is marked as deleted

|-
|sync_nomedia 
|<nowiki><</nowiki>bool<nowiki>></nowiki>true, if file content will not be synced to client

|}

files

files is a folder in the sync GZip containing all down-synced Folders and Files.

Files shall be saved in the same folder structure under the apps file directory (f.ex: Files/js/app.js -<nowiki>></nowiki> <nowiki><</nowiki>apps content root<nowiki>></nowiki>/www/js/app.js)

Existing files shall be overwritten.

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

==References,  Additional Information==

GZipped Sync example:

[https://github.com/phonegap/phonegap-plugin-contentsync https://github.com/phonegap/phonegap-plugin-contentsync]

[https://cordova.apache.org/docs/en/4.0.0/plugin_ref/plugman.html plugman]

[https://www.npmjs.com/ npm]

[http://cordova.apache.org/docs/en/5.4.0/guide/hybrid/plugins/index.html Developing Cordova Plugins] 

[[Kategorie:uncategorized]]

