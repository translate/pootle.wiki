Another list of snags.  Just throw it away when we're mostly fixed. Don't get yourself attached to the list.

# New newer list

## Language mappings

* Adding a new mapping leave mappings stuck in cached state:
  * fetch, state
  * `WARNING Could not import files for languages: es-ES, kab`
  * Add mapping `es<>es-ES`
  * state
  * Does not show es-ES in the list
  * Only appears if you do add,sync,state
* After the first warning there is no way to know what languages aren't mapped
  * YOu get `WARNING Could not import files for languages: es-ES, kab` after first state
  * But subsequently there is no warning
  * We should highlight missing languages always when we issue state, as its a state of the filesystem
* Adding a missing locale code requires us adding this in admin then doing stuff in cli
  * Should we not have an option to create the language code?
  * That makes it pretty easy to import languages
  * But does require that we have access to language name or that users go and update language
  * Maybe better from a GUI

## Adding files

* When you first setup a project you cannot filter what gets added
  * fetch,state
  * add -P /af/
  * Lists that all files have been added, not just the ones you filtered down to
  * sync
  * Everything gets sync'd i.e. your filter has no impact
* If you subsequently add a TP and issue the completely wrong path
  * Added `fr` to FS, fetch, state
  * `fr` listed
  * pootle fs add -P /es/small-lang/one.lang small-lang
  * All `fr` files are listed as added
