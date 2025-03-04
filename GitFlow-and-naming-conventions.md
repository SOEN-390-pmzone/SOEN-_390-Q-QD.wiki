# Gitflow Workflow
There should not be any direct commits to the `main` branch. Instead, changes are pushed to the `develop` branch. The only way for the `main` branch to change is through pull requests from the `develop` branch.
Whenever a new feature is developed, a new branch is made from `develop` with the following naming convention:
```
feature/US-user_story_number-title-given
```

Whenever a release date approaches, a `release` branch is made from `develop` to serve as a milestone of the development. Typically, a release branch follows this naming style:
```
release/vVersionNumber
```
There are a total of 3 release for this project's lifecycle.

If there is ever a need to quickly patch a branch after a pull request is approved, a `bugfix` branch can be created. It follows this naming convention:
```
bugfix/US-user_story_number-fix-title-given
```

The project development follows a methodology based off of the [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
The branch-naming conventions follows a similar structure defined in [this Medium blog post](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534).

# Commits
The main commits used are:
- `feat`
- `fix`
- `docs`
- `test`
- `refactor`

There are many more out there but these will be used the most.

Typically, only the commit header will be enough for pushing changes.
A commit header will look like this:
```
type: description in present tense
```

If needed, a description of the changes may accompany the commit header for clarity.
A complete commit will look like this:
```
Summary:
type: description in present tense

Description:
<Description of change made>
<behavior before the change, behavior after>

Closes <issue code here>
```

Loosely based off of the methodology defined in [this freeCodeCamp blog post](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages).