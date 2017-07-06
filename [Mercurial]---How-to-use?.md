# What is version control system
Ref: https://en.wikipedia.org/wiki/Version_control
# What is Mercurial
Ref: 
- Wiki: https://en.wikipedia.org/wiki/Mercurial
- Homepage and download: https://www.mercurial-scm.org/
# How to use Mercurial
Before we can use Mercurial we need to know how Mercurial works. Mercurial is known that a _version control system_ and developers use it to manage source code and it serves two important purpose:
1. It keeps track of every old version of every file.
2. It can merge different versions of your code, so that teammates can work independently on the code and then merge their changes.

Mercurial was available on many environment as Windows, Unix and Mac.. And most people work with Mercurial through the command line. The command for Mercurial is **hg**:

[![https://gyazo.com/c58c3afedf8312495bd2fc0ef2706fc7](https://i.gyazo.com/c58c3afedf8312495bd2fc0ef2706fc7.png)](https://gyazo.com/c58c3afedf8312495bd2fc0ef2706fc7)

## Clone a project and push changes
    $ hg clone https://www.mercurial-scm.org/repo/hello
    $ cd hello
    $ (edit files)
    $ hg add (new files)
    $ hg commit -m 'My changes'
    $ hg push
## Clone from a branch
    $ hg clone http://your/repo -r branchname
## Create a project and commit
    $ hg init (project-directory)
    $ cd (project-directory)
    $ (add some files)
    $ hg add
    $ hg commit -m 'Initial commit'
## Work with team
When you're working on a team, your workflow is going to look a lot like this:
1. If you haven't done so in a while, get the latest version that everyone else is working off of:
```
    hg pull
    hg up
```
2. Make some changes.
3. Commit them (locally).
4. Repeat step 2-3 until you've got some nice code that you're willing to inflict on everyone else.
5. When you're ready to share:
- `hg pull` to get everyone else’s changes (if there are any)
- `hg merge` to merge them into yours test! to make sure the merge didn’t screw anything up
- `hg commit` (the merge)
- `hg push`
# Resolve conflicts
Use

    hg resolve -t internal:other --all

to accept `theirs` and

    hg resolve -t internal:local --all

to accept `yours`
# fix error: "abort: untracked files in working directory differ from files in requested revision" or "untracked file differs"

    hg revert --all --rev ${1}
    hg commit -m "Restoring branch ${1} as default"

where `${1}` is the number of the revision or the name of the branch. These two lines are actually part of a bash script, but they work fine on their own if you want to do it manually.

This is useful if you need to add a hot fix to a release branch, but need to build from default (until we get our CI tools right and able to build from branches and later do away with release branches as well).

# More detail of Mercurial
Ref: 
- https://book.mercurial-scm.org/read/
- Mercurial notes and tips: http://idratherbewriting.com/jekylldoctheme-separate-outputs/mydoc/mydoc_mercurial_collaboration.html