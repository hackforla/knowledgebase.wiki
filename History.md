Phase 1 (obsoleted in Phase 2)
* No longer applicable
  * Issues created in "website" repository, listed [here](https://github.com/hackforla/knowledgebase/wiki/Resources#past-issues) 
  * Technology evaluation round 1 - Google App Script selected
  * Pilot developed, then code checked in to [this repository](https://github.com/ethanstrominger/gdocs2md-google-app-sscript)
* Applicable
  * HackForLA guide on [How to Set and Delete Reminders in Slack](https://drive.google.com/drive/folders/1Ih54JrtQR6TgIsHG7FHE7HHqVJWk_WVx) identified to use as an example guide for converting to markdown

Phase 2 - Technology Changed
* Technology evaluation round 2, including storing metadata in a database.  Instead of Google App Script:
  * npm packages evaluated
    * gdoc2md clear winner - fully developed, in production, and
  * Node server for conversion
    * uses gdocs2md npm package as a base
  * Django for frontend and backend for Google Doc metadata
  * Django for calling node script to convert Google Doc 
* Code, design, and Wiki documentation further developed
* Google documents created for testing converting documents with different formatting here
* Docker scripts created
* See Home page for links to design, requirements, status, and more


