
3 types of delegation - get, gather, signal
---

#### get

- retrieve value(s) from first willing
- stop iterating handlers

uses `getter` decorator for hooking up, eg

```
@getter(value_to_get, TPTranslateView)
def example_value_getter(sender, **kwargs):
    return "Foo"
```

you can retrieve values in the relevant view as follows 

```
delegated_value = value_to_get.get(sender=self.__class__, self)
```

#### gather

- retrieve values from all willing handlers
- (gather_context_data)
- @provider  / gather_context_data.gather()


```
@provider(value_to_gather, TPTranslateView)
def example_value_provider(sender, **kwargs):
    return "Foo"
```

```
delegated_value = value_to_gather.gather(sender=self.__class__, self)
```



#### signal
  - emit to all handlers
  - (make_object_obsolete)
  - @receiver / make_object_obsolete.send()


