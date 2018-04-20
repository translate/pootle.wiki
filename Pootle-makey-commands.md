## Makey docker commands

Pootle uses a command runner `makey`.

You can use any of the following commands to work with `demo`, `dev`, or `production` images

The following examples will use `production` but you can substitute any of the commands.


## Pulling images

```
makey production pull
```

## Running pootle commands - eg migrate

```
makey production pootle migrate
```

## Running other bash commands with a containerized virtualenv

```
makey production bash whoami
```




