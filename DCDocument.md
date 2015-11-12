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
