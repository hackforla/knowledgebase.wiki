



## Setup for Script to Convert Google Doc to Markdown
### Decisions Needed

- Google Account to use for reading guides stored in Google Drive?  
- Github account used for committing to hackforla repository?
- Where store account and password info?
- What review and testing is needed before launching?

## Google Account and Cloud Project Setup (one time)

See [Create Google Cloud Project Credentials and Token With Script](https://docs.google.com/document/d/1G8wdmTtayEgsVu4F9KdqvGLq_F4Xxecs9dDv17IAER0/edit#heading=h.jg7pw39gg92s)

- Identify Google Account to be used that has read privileges to the Guides google folder
- Create a Google Cloud project for that Google Account
- Generate credentials for the project
- Using the credentials, generate a token
- Set environmental variables (or SECRETS_ for the following using the credentials and token generated in previous section:

GOOGLE_OAUTH_CLIENT_ID
GOOGLE_OAUTH_CLIENT_SECRET
GOOGLE_DOCS_TOKEN

# Changes to Build Process (each build)
Currently a Jekyll site is created using Github Pages.  In order to add this utility as part of the build, the site will be deployed using Github Customized Workflow.  The customized workflow will 
check if token expired. if token expired:
* generates new token using refresh_token
* stores the new token in an env variable (for production, env variables are stored as secrets)
* write markdown from Google docs to _guide-pages dir
* start a server with an API  to process incremental changes

# Web Hook
A webhook will be created in a designated Google Drive directory.  Any time a Google Document is created, updated, or deleted the webhook will generate a markdown and write that markdown to a designated Github location.