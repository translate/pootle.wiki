- [X] Order by in table headings:
  - "Last Acivity" column sorting is also broken (2weeks, 5 days, 6 weeks) ref `/cy`
    - [X] All projects - http://dev.translatehouse.org:8005/projects/
    - [X] Project - http://dev.translatehouse.org:8005/projects/firefox/
    - [X] Language - http://dev.translatehouse.org:8005/af/
    - [X] TP - http://dev.translatehouse.org:8005/af/firefox/
  - [X] "Last updated"
  - [X] Progress bar
- [X] Suggestions: **apart from existing issue #5495 i think this is fixed**
  * Suggestion link with 1 suggestion links to no content ref `cy` (ref https://github.com/translate/pootle/issues/5495)
  * Suggestion link takes you back to same browse page not into editor `/af/firefox/` NOTE this is the suggestion link in the browse table, NOT the vfolder table
- [X] Lozenges in navbar are present with ZERO ref `/cy/firefox/browser/chrome/browser/` they should simply not be present
- [X] Last updated for `pootle-terminology.po` on `cy/firefox/` has a dict not a date
- [X] Lots of whitespace at bottom of screen ref `/cy/firefox/` - **this is caused by sidebar - we can think about separately**
- [X] Checks in `af/firefox/?details` have critical printf and Placeholder.  Follow printf and the first unit has printf, Placeholder and Newline errors. i.e. Newline was not in the expanded list
- [X] Expanded stats see `af/firefox/?details` in checks.  Less... and More... are inverted.
- [X] translate links in subdirs
- [X] Link to 'last update' in header expanded view
- [X] Submitted a change following "Double quotes" check, simple fix.  Returning to expanded stats, the failure count for the check is not adjusted, also the "Translations:Last action" does not point to my change. "Last activity" on the browse table is also not updated.
  * This works correctly on live
- [X] `/af/firefox/browser/` - for not logged in users
  - [X] Progress bars all show 100% <-- **in vfolders**
  - [X] Needs translated are all showing exactly the same count as number of words, for logged in users these are complete.  Thus in this anon view you bounce back unexpectedly, I assume because there actually isn't anything to translate. <-- **in vfolders**
- [X] `/af/firefox/browser/` vfolder `other-firefox` -- Last Activity shows 114 weeks, live shows 2 years ago, limitation of `natural` maybe? - **we can set resolution of natural to handle this - also fixed incorrect dt**
- [X] On `/af/firefox/browser/` and try incomplet for `defines.inc.po` notic we are directed to URL `/af/firefox/browser/defines.inc.potranslate/#filter=incomplete` <- Notice missing slash before `translate`
- Timestamps
  - Use grey styling where they were used in concatenated string previously.  "Last Activity" column and expanded stats
    - [X] "Last updated" is grey should be black
    - [X] "Last Activity" is black should be grey
    - [X] Expanded view:Translations:Last action - should be grey
    - [X] Expanded view:Update:Last action - black should be grey **this one is currently broken on mlo, but this does ~same as EN which is not**
  - [ ] We've lost the tooltip showing the exact date when we however over the humane dates

