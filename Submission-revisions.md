# issues

- only units that are translated or fuzzy get a creation submission
- atm submissions are created separately to when units are saved which means a lot of duplicate code
- whether unit.save triggers a submission creation deps on `_implicit_updated` vars
- risk of code updating units without creating submissions
- no submission recording atm for changes to context/location - we need to record all *diffable* unit changes

# initial steps

- add a signal/handler for triggering submission recording when indiv unit has changed
- remove the submission recording from other places
- add a signal supressor to allow store submission recording
- ensure that all unit create/delete events are recorded