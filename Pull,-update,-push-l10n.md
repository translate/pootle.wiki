
Get translations from PLO

- Get into dev virtualenv
- `make get-translations`
- `git add .`
- `git commit`
- `git push`


Create new POT files

- Get into dev virtualenv
- `make pot`
- `git add .`
- `git commit`
- `git push`


Update translations in PLO against new templates

- Get into dev virtualenv
- `make pot`
- `./pootle/tools/updatepootlepo`
- `make put-translations`
- `git reset --hard HEAD`