## When to open a new branch?
 * When you are implementing a new feature
 * When you are bugfixing
 * When you are writing a test
 * When you are improving the documentation part of the already existing code
 * When you are refactoring an already existing code.

We do **NOT** push anything to _develop_ branch without a pull request. The code in the develop branch should always be a working and peer-reviewed version of the code.

## How to open a new branch?

We follow a name convention for branch names, to make it easier to keep track of changes.

3. We begin naming of branches with one keyword for representing the team.
* _backend-_
* _frontend-_
* _android-_

1. We add another keyword according to the type of the job done within that branch.
  * _feature/_
  * _bugfix/_
  * _test/_
  * _documentation/_
  * _refactor/_

2. Afterwards, we add a descriptive words(at most three or four).  Such as: _signInPage_, _paymentVerification_, _forgotPassword_



At the end, we will have a name in the following format:
      
              <team>-<type>/<description>

### Examples:
1. I am implementing a new feature, let's say the sign in operation in the frontend. I will create a branch as follows:
    
               frontend-feature/signIn

2. We found a bug in the backend side of the payment system, which causes payments to fail with the code 403. Before solving the bug, we create a branch:

               backend-bugfix/paymentFailed403


## When to commit?

It is mostly a style question and personal. However, best practice is commiting for each descriptive substep of the implementation. Because, when the pull request is created, Github creates an automatic changelog list according to the commit history.

## How to commit?

Each commit should have a _**clear and concise message**_, describing the small step done.

We do **NOT** accept commmit messages like these:
* Feature is implemented.
* commit
* minor changes
* oopsie
* wtf
* more changes

![](https://www.freecodecamp.org/news/content/images/2020/07/bad-git-commits.png)

Some good commit message examples:
* updated test data generation
* fixed parsing of --issue-url option.