Debug tests with

```
py.test -vv --debug-tests mytest.log
```


debug sql in code with 

```python
from pootle.core.debug import debug_sql
with debug_sql():
   trigger_some_sql()
```