Pootle requires Redis for operation.  We store cached Django pages, our LRU cache and the latest revision in Redis.

Pootle requires redis to be configured in a certain way to ensure safe operation.  This page gathers that information.

## Settings

```
eviction policy = volatile-lru
```