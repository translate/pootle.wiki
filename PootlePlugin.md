
3 types of delegation
---

- get
   - retrieve value(s) from first willing
   - stop iterating handlers
   - (extract_path)
   - @getter / extract_path.get()

- gather
  - retrieve values from all willing handlers
  - (gather_context_data)
  - @provider  / gather_context_data.gather()

- signal
  - emit to all handlers
  - (make_object_obsolete)
  - @receiver / make_object_obsolete.send()


