# How to Work on an Issue

This won't be very strict, just general steps to follow.

1. Assign yourself to an issue.
    - If you've already been assigned an issue, then that counts as well.
2. Read over the issue.
    - Look for any possible links given or descriptions about the issue/feature.
3. Do any extra research.
    - The more you understand the issue/feature before coding, the less fixing you'll have to do.
4. For features, create a new branch named after the issue.
    - Eg: `git checkout -b issue_with_break_timer_not_resetting` creates a local branch.
       - `git push origin issue_with_break_timer_not_resetting` pushes the branch to github.
       - More info can be found [here](https://stackoverflow.com/questions/1519006/how-do-you-create-a-remote-git-branch).
    - Features should have their own branch to keep the `main` branch clean and bug free (hopefully).
    - This can help the debugger, reviewer, or unit tester, have a unified place of work.
    - Once branch is one github, add a link to the branch as a comment.
5. Commit often.
    - Committing large blocks of code, multiple (unrelated) files, etc. is bad practice, and makes it hard to debug or fix issues with pull requests.
    - Commits should have follow a general guidline/style of referring to the issue's number inside of the commit. This makes sure the commit is then linked inside issue once commits are pushed.
      - Eg: `issue #7 Added CSS styles for Start Timer button`
6. Once the feature is done, leave a comment on the issue saying so, don't close it yet.
7. Make a pull request.
8. Reviewer then goes through the code and checks off that it works.
    - This may involve, unit testing, debugging, and reviewing documentation.
    - The reviewer may need to ping the original assignee for to go back and fix something, add clarity (code comments), etc.