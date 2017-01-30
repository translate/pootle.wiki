## Aims

- provide access to tp_tool api
- clone tps within/between projects
- move tps within/between projects
- update some/all of 1 tp from another
- clone projects
- move projects

## Command suggestions

```
pootle project clone --source=foo --target=baz [--language=…]*
```

```
pootle project move --source=foo --target=baz [--language=…]*
```

## Actions that are needed on units
```
pootle project update --source=foo --target=baz [--language=…]*
```

* Template actions:
  * Add missing units from source to target
  * Remove units missing in source from target
  * Adjust source of a unit in target

default behaviour makes everything
`--translations` restricts default behaviour to update translations only

* Target translation actions:
  * Copy translations from source unit to target unit
    * Copy only if blank
    * Copy only if source unit is newer than target unit


Ryan's suggestion:
```
pootle project update foo --source-lang templates --target-lang bar
```