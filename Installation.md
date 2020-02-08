HASS-WH-Triggers is available via [pip](https://pypi.org/project/hass-wh-triggers/). Deployment depends on what kind of server you are going to run this on. This is a [Flask](https://www.palletsprojects.com/p/flask/) application, so their [deployment options](https://flask.palletsprojects.com/en/1.1.x/deploying/) may be a good resource to get started.

## Example installation on [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about) (Debian)
This assumes you have already installed Python 3 (including the [venv](https://docs.python.org/3/library/venv.html) module), `pip` (and maybe other dependencies that don't ship with the default Debian environment) and _curl_.
```bash
cd /tmp
mkdir hass-wh-triggers
cd hass-wh-triggers
python3 -m venv venv
source venv/bin/activate
pip install hass-wh-triggers
curl -O https://raw.githubusercontent.com/danielperna84/hass-wh-triggers/master/wsgi.py
curl -O https://raw.githubusercontent.com/danielperna84/hass-wh-triggers/master/start.sh
curl -O https://raw.githubusercontent.com/danielperna84/hass-wh-triggers/master/config.cfg
chmod 755 start.sh
# In start.sh set APP_CONFIG_FILE to /tmp/hass-wh-triggers/config.cfg
# In config.cfg set SQLALCHEMY_DATABASE_URI to 'sqlite:////tmp/hass-wh-triggers/settings.db'
# If you are running this on a publicly reachable host, set RP_ID and ORIGIN to match your hostname
./start.sh
# Now browse to your configured host (https://localhost:8443 by default) to access the application
```

## Using [Gunicorn](https://gunicorn.org/)
The method above utilizes Flasks embedded webserver. For production use it is recommended to use a _real_ webserver to handle the connections. Gunicorn is a popular example of such a webserver. Here is how to use this application with Gunicorn using the the paths from above and a self-signed TLS certificate. The `start.sh` and `wsgi.py` are not needed in this case.
```bash
# Install gunicorn
pip install gunicorn
# Create self-signed certificate
openssl req -newkey rsa:2048 -nodes -keyout server.key -x509 -out server.crt
# Run the webserver using your customized config.cfg
APP_CONFIG_FILE=/tmp/hass-wh-triggers/config.cfg gunicorn -w 4 --bind 0.0.0.0:8443 \
hass_wh_triggers.app:app --certfile=/tmp/hass-wh-triggers/server.crt --keyfile=/tmp/hass-wh-triggers/server.key
```

## Using Gunicorn with [Systemd](https://www.freedesktop.org/wiki/Software/systemd/)
[This](https://github.com/danielperna84/hass-wh-triggers/blob/master/hass-wh-triggers.service) is an example unit file to run the application as a service using Systemd. In this case the virtualenv has been created in `/var/www/hass-wh-triggers`, which is where the `config.cfg` is located as well. The application itself and Gunicorn have been installed like in the example above.