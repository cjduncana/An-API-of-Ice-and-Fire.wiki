# When Committing

## When to Commit

Considering the suggestions from [this article][atomic-commits], the following
will guide you when it is time to commit:

*   Commit each fix or task as a separate change.
*   Only commit when a block of work is complete.
*   Commit each layout change separately.
*   Joint commit for layout file, code behind file, and additional resources.

## How to Commit

Follow the rules from [this article][commit-message] when committing:

1.  Separate the subject of the commit message from the body with a blank line.
2.  Limit the subject line to no more than fifty characters.
3.  Capitalize the subject line.
4.  Refrain from ending the subject line with a period.
5.  Use the imperative mood in the subject line.
6.  Wrap the body of the commit message after seventy-two characters.
7.  Use the body of the commit message to explain what changed and why.

[The article][commit-message] contains the details about each of the individual
rules.

### Closing Issues Via Commit Messages

According to [this GitHub article][closing-issues], you can include keywords in
your commit messages to automatically close issues in GitHub. If a commit would
resolve an issue, then list in the commit message after the body all of the
issues that should close when this commit is committed. Remember to separate the
issue list from the body of the commit message with a blank line. The following
is an example of this feature:

`This closes #0, closes #1, and closes #2`

### Commit Emoji

Inspired by [Atom's Git Commit Styleguide][atom-styleguide], you can add the
following emojis at the beginning of the subject line in the commit message:

:art: `:art:` when improving the format/structure of the code

:racehorse: `:racehorse:` when improving performance

:non-potable_water: `:non-potable_water:` when plugging memory leaks

:memo: `:memo:` when writing docs

:penguin: `:penguin:` when fixing something on Linux

:apple: `:apple:` when fixing something on Mac OS

:checkered_flag: `:checkered_flag:` when fixing something on Windows

:bug: `:bug:` when fixing a bug

:fire: `:fire:` when removing code or files

:green_heart: `:green_heart:` when fixing the CI build

:white_check_mark: `:white_check_mark:` when adding tests

:lock: `:lock:` when dealing with security

:arrow_up: `:arrow_up:` when upgrading dependencies

:arrow_down: `:arrow_down:` when downgrading dependencies

:shirt: `:shirt:` when removing linter warnings

[atomic-commits]: http://www.freshconsulting.com/atomic-commits/ "Fresh Consulting: Keep Your Commits Atomic"
[commit-message]: http://chris.beams.io/posts/git-commit/ "How to Write a Git Commit Message"
[closing-issues]: https://help.github.com/articles/closing-issues-via-commit-messages/ "GitHub: Closing Issues Via Commit Messages"
[atom-styleguide]: https://github.com/atom/atom/blob/master/CONTRIBUTING.md#styleguides "Atom: Styleguide"
