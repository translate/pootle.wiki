This is a modified and expanded version of the standard styleguide I distribute in most of my projects.
* It's readable. Three paragraphs.
* It defers users to PEP8, PEP257 and Django's styleguide for nearly everything.
* It covers commit style.
* It includes extremely good references which everybody should know about.

On top of that, I made sure to expand on the bullet point about exceptions. Apparently, it has to be clarified that styleguides are here to nudge devs into clean and readable code, not annoy other devs into less readable code for rules which most forgot the reason for their existence.

**Note: This does not cover javascript at all.**

### Coding style

Please adhere to the coding style throughout the project.

1. Always use 4 spaces for indentation.
2. Lines should not go over ~92 characters. This is not a hard limit, do not make the code less readable.
3. Use double quotes for strings, unless single quotes avoid unnecessary escapes.
4. For everything else, [PEP8](https://www.python.org/dev/peps/pep-0008/).

Remember:
* Always include the standard license header at the top of every file, except for empty files.
* Follow the [Django coding style](https://docs.djangoproject.com/en/1.8/internals/contributing/writing-code/coding-style/) for Django code.
* Styleguides are here to make the code more readable. Prioritize clarity, terseness and efficiency over inappropriate rules. *Know when to make exceptions*.

Also see: 
* [How to name things in programming](http://www.slideshare.net/pirhilton/how-to-name-things-the-hardest-problem-in-programming)
* [Beyond PEP8 - PyCon 2015](https://www.youtube.com/watch?v=wf-BqAjZb8M)


### Commits and Pull Requests

Keep the commit log as healthy as the code. It is one of the first places new contributors will look at the project.

1. No more than one change per commit. There should be no changes in a commit which are unrelated to its message.
2. Every commit should pass all tests on its own.
3. Follow [these conventions](http://chris.beams.io/posts/git-commit/) when writing the commit message

When filing a Pull Request, make sure it is rebased on top of most recent master.
If you need to modify it or amend it in some way, you should always appropriately [fixup](https://help.github.com/articles/about-git-rebase/) the issues in git and force-push your changes to your fork.

Also see: [Github Help: Using Pull Requests](https://help.github.com/articles/using-pull-requests/)


### Need help?

You can always ask for help in our IRC channel, `#pootle-dev` on [Freenode](https://freenode.net/).