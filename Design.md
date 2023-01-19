# Design Configuration
Coming soon

# Phase 1 - Close to Completion
## Overview
* All local
* Fork website repo, clone to local
* Set up and configure script
* Run script
* reads google docs and converts
* writes to local website git dir
* Manually create a pull request

## Process Flow Detail Phase 1

* Run jekyll to create initial version of website
* Fetch all GoogleDocs (as JSON)  in specified folder and subfolders recursively
* Create GoogleDocObjs from GoogleDocs.  GoogleDocsObj has the same structure as JSON with additional methods and attributes
  * Derive a list of markdown elements from each GoogleDocsObj
  * Create markdown from markdown elements using existing npmjs package "toMarkdown"
  * Post processing
    * Derive frontmatter
    * Combine frontmatter and markdown
    * remove blank lines
    * Derive filename from Google Docs description and append "-gdoc" (so that git will ignore if website is derived directly in git).
    * Write file to specified website directory or github (v2) or google doc (could have)


## Phase 2 - Coding not started

Phase 2 Components

* Deploy:
  * Node Server 
    * convert Google Docs to Markdown (using code from phase 1)
    * write either to Github or deployment server
    * write Google Doc basic info to database
* UI Server (Django? React / Node ?) to enter custom data for the database
  * updates markdown generated in 2a/b
  * Database to store metadata for the Google Docs (gets input from 1c and 2)
  * h4la website server - converts to markdown  (gets input from 1b and 3)
* Apps Scripts (Apps Script handles the deployment):
* Apps Script Web Hook - listen for Google Doc changes and call Node server
* Simple Apps Script to execute a URL that brings up the record for the current document 

### Phase 2 Process Flow

* Browser: Enter URL that calls Node Server => 
* Node Server:
  * Creates front matter for Google Docs using database 
  * Reads google docs and converts based to markdown  => 
  * Option A (write to Github) or B (write to deployment server)

Option A - Write to Github

Automatically:

- Write to github google-docs branch => 
- Create pull request to github-pages => 
- approve and merge pull request

Option B - write to deployment server

- Before Jekyll is run, write to directory used as source for Jekyll on deployment

## Phase 3 - autorun - not started
Options
* Google Docs hook
* Scheduled batch jobs
