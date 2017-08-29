Focused on the migration from project_tree to pfs

# Background setup

I have four projects: gnu, nongnu and autognu, autonongnu.  These all align with the project tree styles that can be selected.  These are initially setup on a `stable/2.8.x` based Pootle then migrated to current `master`

# Issues

* Post migration:
  * `None/<language_code>.<ext>` is the Translation path mapping for `gnu` project after migrations. While `/<language_code>.<ext>` is the mapping for `autognu`
> so not sure what gnu should map to but im removing the `None` now
> it was there because if it uses `/po` or `/foo` as its prefixed directory on disk it adds it

  * Project state is untracked.  Do `pootle fs fetch nongnu` then `pootle fs state nongnu` and then the project state is `Untracked files (1)`.  I'm not sure if this is intentional, but requires quite a fast learning curve.  My assumption would be that after this migration the files are in sync, perhaps that is too risky but it would eliminate a lot of risk.
> not sure what is best, but i think i tested it with the assumption of running update/sync stores after, which i think does the `add` atm
> actually looking at the code it should work. Having said that if the file has never synced i think it would show as `untracked`

# Other Issues

Not directly related to the migration.

* sync from Pootle to FS doesn't update PO last translator header

