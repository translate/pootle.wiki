Let's consider these commands:
- old:
`update_stores`, `sync_stores`

- pootle fs:
`fs merge --pootle-wins`, `fs sync`

They have equal behaviour for the most common cases if different units are changed then all changes are applied.

 ***

- translated unit in file
- translated another unit in pootle

***

- added new unit to file
- translated existing unit in pootle

***

- deleted existing unit from file
- translated another existing unit in pootle

***

Having to say that you wouldn't expect units to be deleted from Pootle if you use `--pootle-wins` option. But this is right behaviour.