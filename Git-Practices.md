# Preface
While it is best practice to write meaningful commits, you do not need to adhere to the template specified in the Git Commit document. However, this does not mean you can write arbitrary commits! All git commits must refer to an issue. Git issues and branch naming are enforced. Pull requests are approved by your trainer and denied if you exceed the 100 lines of code limit.

# Branching Model

## Feature Branches
These are the branches that should contain the actual development work. They should:
* Be named something specific (i.e. not just feature/login, but feature/login-user-scaffolding). Generally, the more specific the better, although creating a branch called "fix/typo-error" is clearly overkill. Use your discretion.
* Usually only contain one or two commits (commits can be squashed if necessary). If you find yourself on a feature branch with many commits that is not necessarily a bad thing, as the feature you are working on might be complex enough to warrant multiple commits. However, if you find yourself wanting/needing to add/modify/remove code for things that are unrelated to whatever the feature branch that you are working on is supposed to contain (i.e. fixing a problem you found in login while your branch is for modifying registration), please restrain yourself. Simply open an issue in github to track what you have found/want to do (See Github Issues), and continue on with the work of the feature branch.
* Always branch off development, and always merge back into it.
* Be deleted after they have been merged back into development.

## Feature Branch Naming
All feature branches should have a descriptive name, as described above. However, it is also often convenient to group the branches into categories. You can use whatever categories you like, as long as they make sense. Here is a list of common categories, and what they are used for:
* feature - An actual feature (i.e. adding NEW functionality to the code).
* refactor - Refactoring existing code, possibly changing existing functionality in the process.
* bugfix - Fix a bug that was found in the code.
* style - Updating/fixing code style (i.e. making it Google style compliant, for example).
* doc - Adding/updating documentation for the code.
* chore - Doing miscellaneous grunt work, such as file moving, renaming, etc.

In addition to a category, all feature branches (of whatever category) should ALWAYS have an associated issue number included in the name, which references an issue on github that contains a detailed description of the branch and why it is necessary, what needs to be done on it, etc. For example, if I want to add a new feature "random number generation" to my code, and I have opened issue #387 on github about it, I might name my branch feature/387-random-number-generation.

You might argue that:
Assigning each feature branch to a category is extra work
Having long branch names like that is too much to type
Putting the issue # in the branch name is unnecessary, and does not add any benefit

However, what this process does is make it as clear and explicit as possible for both new developers coming on to a project, as well as future you, how the project development is organized, and how the code is logically laid out. This benefit far outweighs a little additional typing (which can be greatly reduced by auto completion anyway).

## Merging a Feature Branch into development
Once you have finished working on a given task/feature/whatever then you should do the following to merge it back into development (after you have finished your final commit on the branch).

git checkout development
git merge --no-ff feature/123-my-awesome-feature

The --no-ff option tells git not to do a fast forward merge, and actually create a merge object, which is just a technical way of making it easier to roll back changes that break things.

## Deleting a Merged Feature Branch
After merging a feature branch, you can delete it from your local repo by doing the following from the development branch (or really any branch that is not the feature branch you are trying to delete):

git branch -d feature/123-my-awesome-feature

If you need to delete it from github as well, you can do:

git push origin :feature/123-my-awesome-feature

Note the : in the code above it will not work without it. If you have a bunch of branches on your local repo that don't exist on github, and you don't want/need them anymore (i.e. they have been merged), you can delete them en masse by doing:

git remote prune origin

# Github Issues
As stated in Feature Branch Naming, all feature branches should have an associated issue on github. All issues created in github should:
* Have the SAME name as the feature branch they correspond to. Yes it can be a bit of typing, but you only have to do it once.
* Have all commits associated with the issue (that are on the corresponding feature branch) show up on the issue page. This can be done by referring to the issue # in the commit message with a #, (i.e. #139 for issue 139).  See also Commit Messages.
* Close Git issues upon completion. This can be done on Github or by using the “fixes” keyword and specifying the issue number in your commit like so, “This fixes #139”.
* Contain a high level description (suitable for a project manager or developer generally familiar with how the code works, but not necessarily an expert in the specifics). The amount of description should be directly proportional to how important/complex whatever the issue addressing is.

# Commit Sizing
You should have a relatively large number of smaller commits when working on the project. Waiting until you have everything working and then committing things all at once is NOT proper use of git or version control in general. Every time you:
* Complete implementation of a feature
* Make progress in debugging a feature
* Fix a bug
* Scaffold a class
* Fix up the style of the code
* Add/modify test code
* Update documentation
* Move/rename files

You should create a commit for whatever you did. Each of these tasks should generally have their own commit. This may seem pedantic, but it makes for fine-grained/easy stepping back through history to figure out what change broke something. In addition, if you have an "and" anywhere in your commit message, that probably means that the commit should be split into multiple commits.

# Commit Message
Below is a git commit message template that will help you to write good commit messages. You do not have to follow it, but doing so will ensure the quality of your commit messages, which will be helpful not only for others, but also for when you have to step back through your commit history to find a breaking change. If your messages are things like "in progress commit", "working on feature xxx", or "Fixed bug", that is not helpful to anyone including future you. However, that does not mean that every time you forget to save before committing, made a typo, forget a semicolon somewhere, etc. that you MUST use this commit template. This template should generally be used for more substantial commits, as described above.

Git commit message template
<type>(<scope>): <subject>

List of types:
* feat (new feature) 
* fix (bug fix) 
* docs (changes to documentation) 
* style (formatting, missing semicolons, etc; no code change) 
* refactor (refactoring production code; i.e. no functionality change) 
* test (adding missing tests, refactoring tests; no production code change) 
* chore (updating grunt tasks etc; no production code change)

Important
In addition, all git commits that are on feature branches (see Feature Branches) should refer to the issue associated with that feature branch. This will make the commit show up on github under the associated issue, making the code development process much more self documenting.


Example messages
Here are some examples of good git commit messages, using the template.
Example 1
Feature(login): created login screen #123
Example 2
Fix(registration): When receiving a registration post, data was not being persisted #123
Example 3
refactor(login, registration): decoupled method X into method Y and Z #123

Notice the “feature(login) ..." follows the format <type>(<scope>): <subject> as described in the message template above. It indicates the addition of a feature (i.e. new functionality) that impacts the "login" component, and also provides a brief description. 

# Frequently Asked Questions
Should commits be added to a feature branch for every test before the implementation code is added, and then another commit for the implementation code?
A commit should be added for every new test before the implementation code. And then a feature commit for the implementation code.

When fixing a git issue, should only the issue itself be addressed, or should the git commit message include the change implemented as well as stating the issue ID?
So long as you following <type>(<scope>): <subject>, how you are providing the brief subject/description is at your discretion.

Is a fix commit used only if an issue has not been added into github issues regarding a fix?
There should always be a git issue opened for every issue. Your fix type commit should be "This fixes #n" where n is the git issue number.

Do we always delete branches after merging, even if there is still some work to be done on the branch, but changes were needed from the branch?
Delete a branch the moment the work on the branch is complete.

Just to clarify, this is only if an issue is already open about this specific feature, correct?
Every branch should have a git issue associated with it.
