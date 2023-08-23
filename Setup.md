The package has more or less the following structure:

```
.
└── ska_api
    ├── app.py                # the WSGI app
    ├── authentication.py     # provides a utility class to perform authentication, a bare-bones flask-httpauth
    ├── blueprints            # all different endpoints are contained in "blueprints":
    │   ├── auth.py           # - provides endpoints for authentication/authorization
    │   ├── astromon.py       # - provides endpoints to retrieve astromon images
    │   └── private.py        # - an example blueprint that provides a method that requires authentication
    └── settings
        ├── devel.py          # configuration options to run locally
        ├── production.py     # configuration options to run on kadi
        └── test.py           # configuration options to run on kadi-test
```

Most configuration can actually live out of this repository. What is specified in the settings is the SKA_API_CONFIG_DIR directory. At configuration time, the app reads all python scripts in this directory. This allows configurations at the blueprint level.

These are the values I am currently using:
- devel: `SKA_API_CONFIG_DIR='/Users/javierg/SAO/flask_apps/api-data/web-kadi-test/config'`
- test: `SKA_API_CONFIG_DIR='/proj/sot/ska/jgonzalez/apps/api-data/web-kadi-test/config'`

In test, this directory currently looks like the following. Note that there is a config for a blueprint, and a top-level one that includes a top-level config:
```
jgonzale ~ $ ls /proj/sot/ska/jgonzalez/apps/api-data/web-kadi-test/config/
astromon.py  config.py
```
Inside `config.py`, there is a `PASSWORDS` variable that specifies the location of a file with passwords.

## Adding a password

I currently offer no endpoint to add/change users, so this needs to be done manually. As user kadi, using the kadi-test environment (`/export/servers/kadi/ska3`) run the following:
```python
from werkzeug.security import generate_password_hash
import getpass
password = getpass.getpass()
encoded_pass = generate_password_hash(password, 'sha256')
```
and add the encoded password to the password file.

# Apache configuration

The actual script being run is in
```
/proj/web-kadi-test/wsgi-scripts/ska_app.py
```

and this is set in `/proj/web-kadi-test/conf/extra-apps.conf`:
```
WSGIScriptAlias /ska_api /proj/${server_name}/wsgi-scripts/ska_app.py
```

This is required for authentication to work:
```
WSGIPAssAuthorization On
```
otherwise, apache does not forward the `Authorization` header to the API.

There are two ways to deploy the app:
- Frontend on kadi. This needs changes in `http.conf` to add the corresponding directory:
  ```
  Alias /ska/ /proj/${server_name}/htdocs/ska/
  <Directory /proj/${server_name}/htdocs/ska>
  Order deny,allow
  Allow from all
  </Directory>
  ```
- Frontend on icxc. This needs changes to add icxc to Access-Control-Allow-Origin.
  Don't know how (https://github.com/sot/web-kadi/issues/7)