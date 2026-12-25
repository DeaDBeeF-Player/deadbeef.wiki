Some ideas about how to structure your PRs to make everyone's lives easier.

When we discover a bug, we use `git bisect` to find the commit responsible for it.

To make this process quicker and less painful, it's good to have multiple small commits. Give them meaningful commit messages, include the issue number, etc.

Please don't mix large code reformats with logical changes. Try to keep these in separate commits.

Indentation changes are fine, because git and GitHub can ignore whitespace changes.
Renaming files should be fine too, most of the time.

But moving large blocks of code is bad: it makes it impossible to see what has really changed.

It's not recommended to squash refactoring commits with code change commits.

Try reading your own diff, and see if you can understand what has changed, and whether it can be done better.

See also [[Code guidelines]].

Thanks for your consideration.
