## Makey docker commands

Pootle uses a command runner `makey`.

You can use any of the following commands to work with `demo`, `dev`, or `production` images

The following examples will use `production` but you can substitute any of the commands.


## Pulling images

```
(host) makey production pull
```

## Running pootle commands - eg migrate

```
(host) makey production pootle migrate
```

## Running an interactive shell

```
(host) makey production shell
(app) 
```

## Running other bash commands with a containerized virtualenv

```
(host) makey production bash whoami
```




