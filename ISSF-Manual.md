## File structure

This project consists of a number of folders, each with a set purpose.

Here are the purposes of the main folders and files:

* `apps/`: This folder is where almost all of the backend python code and site templates are written
  * `details/`: This folder contains the site templates, forms, urls, views, and all other backend code for the viewing and contributing of records
    * `templates/`: This folder contains all the templates for the pages related to viewing and contributing records
    * `forms.py`: This file contains all the forms related to contributing records
    * `views.py`: This file contains the code related to rendering all the pages related to viewing and contributing records
    * `urls.py`: This file maps URL paths to views from `views.py`
  * `frontend/`: This folder contains the site templates, forms, urls, views, and all other backend code for the front page of the site, as well as contributing new tips and FAQ entries
    * `templates/`: This folder contains the templates for the front page of the site, as well as for contributing new tips, FAQ entries, and changing the who feature on the front page of the site
    * `forms.py`: This file contains the forms for searching, as well as contributing new tips, FAQ entries, and changing the who feature on the front page of the site
    * `views.py`: This file contains the code related to rendering the front page, contributing new tips, FAQ entries, and changing the who feature on the front page of the site
    * `urls.py`: This file maps URL paths to views from `views.py`
  * `issf_admin/`: This folder contains the site templates, forms, urls, views, and all other backend code for performing various basic tasks
    * `templates/`: This folder contains all the templates for pages related to basic tasks
    * `forms.py`: This file contains all the forms related to performing basic tasks
    * `views.py`: This file contains the code related to rendering all the pages related to performing basic tasks
    * `models.py`: This file contains all the models related to performing basic tasks
  * `issf_base/`: This folder contains the base code for various things
    * `templates/`: This folder contains the base templates used by all other pages
    * `models.py`: This file contains almost all the models used for the site
    * `utils.py`: This file contains utility functions needed for all other apps
* `data/`: This folder contains various files that are copied into the Docker containers when they are started up
  * `nginx/`: This folder contains configs for the nginx container
    * `nginx.conf`: This file is the main config file for the nginx container
  * `postgres/`: This folder contains data and scripts that are used in the postgres container
    * `clean_db.sql`: This file is used to remove sensitive data from the database
    * `dummy_database.pgsql`: This file contains a dump of a database which is loaded by `./scripts/postgres_setup.sh` for testing while working on the site locally
* `docs/`: This folder contains HTML documentation for our backend code
* `export/`: This folder contains files used when creating zipfile exports of data
  * `README within exported zip files.txt`: This file is copied into exported zipfiles as `README.txt`
* `issf_prod/`: This folder contains the base files for the issf Django app
  * `.env.dist`: This file contains a list of dummy environment variables. Copy this file to `.env` before starting testing
  * `settings.py`: This file contains settings for the Django app
  * `urls.py`: This file contains the base definition of urls, including the importing of urls from the apps
* `scripts/`: This folder contains various scripts to assist with development
  * `reports/`: This folder contains various scripts for the generation of reports
  * `build_docs.sh`: This script uses sphinx to automatically build HTML documentation for our code
  * `_build_docs.sh`: This is the script that gets ran in the web container to build the sphinx documentation
  * `docker_nuke.sh`: This script nukes all docker images, volumes, and containers
  * `issf_shell.sh`: This script opens a bash shell in the issf web container
  * `postgres_clean_db.sh`: This script cleans the database, removing any sensitive data
  * `postgres_setup.sh`: This script wipes the database and populates it with the data from `data/postgres/dummy_database.pgsql`
  * `postgres_shell.sh`: This script opens a bash shell in the database container
  * `restart_web.sh`: This script restarts the issf web container
  * `web_collectstatic.sh`: This script watches for changes in the contents of `static_root/`, and automatically runs `python manage.py collectstatic` in the web container when anything changes
* `sphinx/`: This folder contains the config and template files for the auto-generated HTML documentation
  * `conf.py`: This file contains the config settings for sphinx
* `static_root/`: This folder contains all static assets for the site
  * `css/`: This folder contains the CSS files for the front page
  * `details/`: This folder contains all CSS, images, and JavaScript code for the details and contribution pages
  * `frontend/`: This folder contains all CSS, images, and JavaScript code for the front page
  * `img/`: This folder contains various images used in many places around the site
  * `issf_base/`: This folder contains a wide variety of bundled libraries, fonts, as well as a large amount of our JavaScript and CSS code
  * `js/`: This folder contains many bundled libraries, as well as the data for the chloropleth layer
    * `libs/`: This folder contains many bundled libraries
    * `chorodata.json`: This file contains the data for the chloropleth layer
  * `pdf/`: This folder contains PDF forms for submitting a new profile
  * `reports/`: This folder contains CSS and JavaScript code for reports

## Adding new layers

Adding new layers is possibly the furthest thing possible to a simple process. To add a new layer, you need to do the following:

1. Create a model in `apps/issf_base/models.py` corresponding to the records of that label
    * You can refer to any of the existing models in `apps/issf_base/models.py` that start with *SSF* as an example
2. Create a corresponsding table for this model in the database
    * Django can handle this for you automatically, by using Django migrations
3. Create a function in the database to generate a core_record_summary for this record type
    * You can use the code for `profile_summary_update` in the database as a reference
4. Add that new function to the `update_tsvector_summary` function in `apps/details/views.py`
    * You can basically just copy-paste an existing if statement there, but leave out the tsvector since we no longer use it
5. Create a new template and view in `apps/details` that can handle displaying the records
    * Once again, you can use any of the existing records as an example
6. Add a URL for this new view to `apps/details/urls.py`
7. Update `get_redirectname` from `apps/issf_base/utils.py` to handle resolving this new URL
8. Create a form in `apps/details/forms.py` for submitting and editing this record type
    * You can use an existing model type as an example for how to do this
9. Edit `details/contribute` to feature this form
    * You can also use an existing form for this as an example
10. Implement a view to handle the submission of the data
    * You can also use an existing form for this as an example
11. Update `frontend_data` from `apps/frontend/views.py` to handle searching based on title properly for your specific model type
    * How this is done depends on how you structured your model, but for the most part you can copy and paste some of the existing code there
12. Create some test records of this type
13. Create a database dump containing this data

## Re-building documentation

To assist developers, we have a system to auto-generate HTML documentation for our backend code using sphinx.
To do this, sphinx automatically reads and parses the [reStructuredText docstrings](https://thomas-cokelaer.info/tutorials/sphinx/docstring_python.html) and [type hints](https://docs.python.org/3/library/typing.html) in our python code, so ensure when adding new classes or functions you use these things.

### Rebuilding documentation

To rebuild documentation, do the following:

1. Ensure the site is up and running, including having the database loaded via `./scripts/postgres_setup.sh`
2. Run the script `./scripts/build_docs.sh`
    * This script will automatically install sphinx and all sphinx plugins we use in the web container, and then build the documentation

The new, updated documentation will now be in `docs/`, which you can commit to git along with your changes.

## Miscellaneous details

### Profile Percentage

The percentage for an ISSF profile is calculated as the number of fields filled, divided by the number of total fields (32), multiplied by 100 to get it as a whole number percentage.

Code (apps/details/views.py, lines 1148-1155):

```python
# make sure same attributes with different values aren't counted more than once
seen_fields = set()
for field in main_attributes_formset.cleaned_data:
    if (field['attribute'] not in seen_fields) and is_filled(field):
        fields_filled += 1
        seen_fields.add(field['attribute'])

percentage = (fields_filled / total_fields) * 100
```