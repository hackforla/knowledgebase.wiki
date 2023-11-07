# Setup
These are general steps.  Your application may have more specific steps.  The steps presume you have set up the development environment for the app.

- Setup (activate) python env
- Identify directory for saving JSON files.  If none created, use `core/initial_data` if you want to be consistent with people depot.
- If applicable, run script from terminal to set up dev environment settings that at a minimum sets DJANGO_SETTINGS_MODULE.  It may already be incorporated into your scripts.  Here is an example of a script:
```
#!/bin/bash
(return 0 2>/dev/null) && sourced="true" || sourced="false"
if [ "$sourced" != "true" ]; then
    echo "Error, script not sourced.  Please run 'source ./set-dev-settings.sh'"
    exit 1
fi
export DJANGO_SETTINGS_MODULE=DjangoRestApisPostgreSQL.dev_settings
#!/bin/bash
(return 0 2>/dev/null) && sourced="true" || sourced="false"
if [ "$sourced" != "true" ]; then
    echo "Error, script not sourced.  Please run 'source ./set-dev-settings.sh'"
    exit 1
fi
export DJANGO_SETTINGS_MODULE=DjangoRestApisPostgreSQL.dev_settings
```

# Create JSON file with data

## Autogenerate JSON
After the data has been entered into the database, you can use any of these commands to autogenerate JSON:

```
python3 manage.py dumpdata <app_name>.<model_name> > <filename>.json
python3 manage.py dumpdata <app_name> > <filename>.json
python3 manage.py dumpdata > <filename>.json
```

Examples:
```
python3 manage.py dumpdata knowledgebase.gdocs > fixtures/knowledgebase-gdocs.json
python3 manage.py dumpdata auth > auth.json
python3 manage.py dumpdata > alldata.json 
```

- Edit JSON file
  - **Format document:** Use your editor's autoformat for better readability.
  - **Remove extraneous non-json**: The JSON file may have output that is generated before the JSON data.
  - **Remove unneeded data:** Remove data for models if you don't want the data to be included.

Here's an example of dump of person data:

```
[
  {
    "model": "myapp.person",
    "pk": 1,
    "fields": {
      "first_name": "John",
      "last_name": "Snow"
    }
  },
  {
    "model": "myapp.person",
    "pk": 2,
    "fields": {
      "first_name": "Paul",
      "last_name": "McCartney"
    }
  }
]
```


## How To Autogenerate Security Groups and Permissions (Authentication and Authorization) JSON
`python3 manage.py dumpdata auth > auth.json`

# Methods for Loading Data
**Method 1:** Create a data directory and migration script.  

1. Create a data and data/migrations directory below the top level Django directory (where manage.py exists)
2. Create empty __init__.py in data and data/migration directories
3. Add json files to data directory
4. Create your first script with a dependency on an existing migration script that creates a model.

Example code if store is the name of the app:
```
Script name: 0001_author_data.py

from django.db import migrations

def loadJsonData(__app, __schema_editor):
    print("Loading JSON data for books")
    call_command('loaddata','../author_data.json')
    
class Migration(migrations.Migration):
    dependencies = [("store", "0006_customer_data"),]
    operations = [ migrations.RunPython(loadJsonData),]
```
5. For each subsequent script do the same as above, but change dependencies to be the previous data script.  For example:
def loadJsonData(app, schema_editor):
```
...
...
class Migration(migrations.Migration):
    dependencies = [("store", "0006_customer_data"),]
    operations = [ migrations.RunPython(loadJsonData),]
```

## Method 2: Manually Loading Data
- Run a script or run commands from terminal to load data.

Example script:
```
source scripts/set_dev.sh
python3 manage.py loaddata <json data directory>/<filename>.json
```


# Resources
- [django 3.1 docs on initializing data](https://docs.djangoproject.com/en/3.1/howto/initial-data/)
- [Automating Data Seed for Tests](https://rmdra08.medium.com/automate-data-seeding-in-tests-for-django-applications-67369373d6b9)

