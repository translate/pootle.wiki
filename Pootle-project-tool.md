## Aims

- provide access to tp_tool api
- clone tps within/between projects
- move tps within/between projects
- update some/all of 1 tp from another
- clone projects
- move projects

## Commands

```
pootle project clone foo --target-project=baz [--language=…]*
```

```
pootle project move foo --target-project=baz [--language=…]*
```

## Actions that are needed on units
```
pootle project update foo --target-project=baz [--language=…]*
```

* Template actions:
  * Add missing units from source to target
  * Remove units missing in source from target
  * Adjust source of a unit in target

default behaviour makes everything
`--translations` restricts default behaviour to update translations only

```
pootle project update foo --target-project=baz --translations [--language=…]*
```
This command will update `baz` project with translation from `foo` project.


* Target translation actions:
  * Copy translations from source unit to target unit
    * Copy only if blank
    * Copy only if source unit is newer than target unit


Next steps:

* Add `--source-language`, `--target-language` options:
```
pootle project update foo --source-language templates --target-language bar
```
