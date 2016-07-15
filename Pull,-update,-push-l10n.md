
Get translations from PLO

- Get into dev virtualenv
- `make get-translations`
- `git add pootle/locale/*/*.po`
- `git commit`
- `git push`


Create new POT files

- Get into dev virtualenv
- `make pot`
- `git add pootle/locale/templates/*.pot`
- `git commit`
- `git push`


Update translations in PLO against new templates

We commit these to VCS because we want template updates in one batch and want to be able to see user translations clearly from template updates.

- Get into dev virtualenv
- `make pot`
- `./pootle/tools/updatepootlepo`
- `git add pootle/locale/*/*.po`
- `git commit`
- `git push`
- `make put-translations`
- `git reset --hard HEAD`