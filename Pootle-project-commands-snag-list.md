- [x] Update can remove existing translations with empty strings
- [x] Unable to clone any TP after project already created
    - CommandError: {'code': [u'Project with this Code already exists.']}
    - This raises the point about what to do if a previous project was already there. I guess a `--force` or such should be provided to allow copying a TP to an already existing proj.

- [ ] Cloning of TPs fails if there is a filled PO_DIRECTORY for a project
- [ ] Moving a single TP to a new project doesn't remove stats for previous project, so the TP is still listed there.
- [ ] Cloning a project unmutes muted failing checks.
- [ ] Cloning a project does not copy suggestions. Not sure if that is intended.
- [ ] `update` (no `--translations`) does not add TPs in source to target. Not sure if that is intended.