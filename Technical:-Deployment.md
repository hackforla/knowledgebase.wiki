## Prerequisites
- Installed Git, Nosw, python, postgres, python IDE (pycharm or vscode recommended), postgres IDE (for example, DBVisualizer)
- Knowledgebase cloned or forked

## Knowledgebase 

## Setup for Script to Convert Google Doc to Markdown

### Decisions Needed

- Google Account to use for reading guides stored in Google Drive?  
- Github account used for committing to hackforla repository?
- Where store account and password info?
- What review and testing is needed before launching?

### Generate a personal GitHub token (one time)

This is required if you want to write the markdown to GitHub.  You can also write markdown to local files, which can be a repo.

- Open [Settings=>Developer Settings=>Personal Tokens](https://github.com/settings/tokens) in GitHub
- [Generate](https://github.com/settings/tokens/new) a classic GitHub token for your github account with repository privileges 
- Select `public_repo` for scope
- Copy the token after it is created - you won't be able to copy it once you navigate away from the create token screen.  You will use it when creating a .env file.
- Add or update GITHUB_TOKEN  value in .env in root folder.  If it does not exist, copy .env.EXAMPLE to .env

### Google Account and Cloud Project Setup (one time)

See [Create Google Cloud Project Credentials and Token With Script](https://docs.google.com/document/d/1G8wdmTtayEgsVu4F9KdqvGLq_F4Xxecs9dDv17IAER0/edit#heading=h.jg7pw39gg92s)

- Identify Google Account to be used that has read privileges to the Guides google folder

**Manual Process**
- Create a Google Cloud project for that Google Account
- Generate credentials for the project
- Using the credentials, generate a token
- Add or update .env in the root directory for credentials and token generated in previous section:

```
GOOGLE_OAUTH_CLIENT_ID
GOOGLE_OAUTH_CLIENT_SECRET
GOOGLE_DOCS_TOKEN
```

**Automated Process**
Run ./generate-token.sh (if regenerating token, remove GOOGLE_DOCS_TOKEN variable and if desired, GOOGLE_OAUTH variables)

## Web Hook
A webhook will be created in a designated Google Drive directory.  Any time a Google Document is created, updated, or deleted the webhook will generate a markdown and write that markdown to a designated Github location.  This has not yet been implemented.

### Install npm packages
cd utils
yarn
cd gdocs2md
yarn
cd ../googleoauth2-utils
yarn
cd ..
./generate-markdown-actual.sh (used in test temporarily)

## Local Django Server and Database Setup
### Prerequisites


### First Time Set up:

1. Install and start PostGres
1. Fork repository in github
1. Clone fork
1. From terminal:

```
cd DjangoApisPostgreSQL
python3 -m venv venv
source ./activate.sh
pip install -r requirements.txt
# runs migration on database, creates admin user, and starts server
./start-dev.sh
```

From a second terminal:
```
cd DjangoApisPostgreSQL
./activate.sh
./populate-seedddata.sh
```

Since you started the server in the previous step, you can skip the next section.

### Start Server

1. Start Postgres
1. From terminal:

```
cd DjangoApisPostgreSQL
source ./start-dev.sh
```

or

```
./start-dev.sh
```

### Activate Python when you open terminal

If you need to open the terminal for other reasons than running start-dev.sh, you can manually run:

```
source ./activate.sh
```

### Modifying Schema

1. Modify models.py.
1. Kill server started with ./start-dev.sh
1. `./start-dev.sh` will automatically migrate.

### Regenerating Migration Scripts

1. Kill server started with ./start-dev.sh
1. From postgres using postgres db: `delete from django_migrations where app='knowledgebase'
1. From postgres IDE: drop any tables that begin with postgres
1. Remove knowledgebase/migrations directory using gui or with command `rm -rf knowledgebase/migrations`
1. `./start-dev.sh` will automatically regenerate migrate scripts.
1. localhost:8000/admin
1. Log in with admin for username and password
1. Populate Gdoc table, set Google ID to `1rGLToDtbpnhKtkIcdcVQA3N3hWbyKFEs_BUmuD90VaE`
