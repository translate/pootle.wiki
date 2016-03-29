
3 types of delegation - get, gather, signal
---

- get
   - retrieve value(s) from first willing
   - stop iterating handlers

uses `getter` decorator for hooking up, eg

```
@getter(extracted_path, TPTranslateView)
def extract_tp_path(sender, **kwargs):
    return kwargs["view"].request_path
```

you can retrieve values in the relevant view as follows 

```
path, directory, path_extra = extracted_path.get(sender=TP)
```



- gather
  - retrieve values from all willing handlers
  - (gather_context_data)
  - @provider  / gather_context_data.gather()

- signal
  - emit to all handlers
  - (make_object_obsolete)
  - @receiver / make_object_obsolete.send()


