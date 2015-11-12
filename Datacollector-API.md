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
