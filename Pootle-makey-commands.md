## Makey docker commands

Pootle uses a command runner `makey`.

You can use any of the following commands to work with `demo`, `dev`, or `production` images

The following examples will use `production` but you can substitute any of the commands.


## Pulling images

```
(host) makey pull production
```

## Running commands inside a container

All of the following commands run inside of containers


## Running pootle commands - eg migrate

```
(host) makey production pootle migrate
```

## Running an interactive shell

```
(host) makey production shell
(app) pootle --version
Pootle 2.9.0rc1 (Django 1.10.8, Translate Toolkit 2.2.5)
```

## Running other bash commands with a containerized virtualenv

```
(host) makey production bash whoami
pootle
```




