# Reviewer Determines New Document is Ready for Production

Role: Review Committee member

Note: URLs listed below are not implemented

Log in to system (https://hackforla.org/knowledgebase)

Opens record for new document in Knowledgebase Postgres database that stores KB info about google docs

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

