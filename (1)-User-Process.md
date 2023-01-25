# Reviewer Determines New Document is Ready for Production

Role: Review Committee member

Note: URLs listed below are not implemented

## Manually enter info into Knowledgebase System

1. Open document.  Copy the id from the URL.  The id is the string after "document/d/" and before the next /.  For instance, if the URL is https://docs.google.com/document/d/1xbSEeJ/edit#heading=h.bhu3xwabsivh then the id will be 1xbSEeJ.
1. Log in to system (https://hackforla.org/knowledgebase)
1. Select Add next to GDocs.  
1. Paste the id into the Google ID field.
1. Fill in the rest of the data.  If you don't see a value in the list you can add values.
<img width="600" alt="image" src="https://user-images.githubusercontent.com/32078396/214390404-2e619249-2875-42e0-94bf-354aaf8bc989.png">

## Enhancements

1. Opens record for new document in Knowledgebase Postgres database that stores KB info about google docs

Phase 2A: Adds record, manually enters info on doc including id/ created in step 1

Phase 2B: Selects from list of unpublished documents in specified google dir with certain tags

Adds Filter Topic data to the KB database
        

HackForLA filter on guides





Django Admin Screen for publishing a new document:

Phase 2A

Google DOC ID  [        ]

Title                     [       ]

HackForLA Slug [       ]

Practice Area     [       ]

Tools                  [       ]

…

[ Publish ] =>


Phase 2B

List of unpublished documents


Clicks "Publish" or "Save / Publish Later" - if select Publish =>
generates markdown

copies to github

triggers new build

