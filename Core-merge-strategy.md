Evernote's old fork: https://github.com/evernote/pootle/

Basically:
 * [x] Move from Bugzilla to Github for issue tracking
 * [x] Open up improved channels of discussion for collaborative development on both sides.
 * [x] Move Evernote's work to the `core` branch on translate/pootle.git
 * [x] Reduce unnecessary diff noise between the two forks
 * [x] Complete a full review of all the differences between master and core
 * [x] Take notes of any dropped features or changes that need to be worked on post-merge
 * [ ] Backport all schema changes and migrations to `stable/2.6.0`
 * [ ] Rename `master` to `old/2.6.0`
 * [ ] Rename `core` to `master`
 * [ ] [Migrate translations to core](https://github.com/translate/pootle/issues/3357)
 * [ ] Reintroduce missing features (through plugins, etc)
 * [ ] Wipe ALL migrations from `core` and [move to native django migrations](https://docs.google.com/a/translate.org.za/document/d/1EcPXt4adCTllwONVZ5XXwZYreaccZs360YQriwZiFHw/edit#)
 * [ ] Prepare a release on `stable/2.7.0`
 * [ ] Release 2.6.0 as a transitional Pootle version
 * [ ] Release 2.7.0 final

# Git merging

Initially we planned to merge master and core in some magic merge.  That plan is now dropped.  The code review and merges into core will happen instead.  Missing features are reimplemented after core rename.