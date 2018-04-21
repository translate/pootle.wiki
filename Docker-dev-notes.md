## Setup a docker environment

Following the guide at https://github.com/translate/pootle/wiki/Docker-setup-notes

## Pull the required images

```
(host) makey pull production
```

## Migrate the and initialize the database

The `--no-projects` flag is optional

```
(host) makey production pootle migrate
(host) makey production pootle initdb --no-projects
```

## Create and a verify a superuser

assuming you create a user with username of "pootleadmin"

```
(host) makey production pootle createsuperuser
(host) makey production pootle verify_user pootleadmin

```
