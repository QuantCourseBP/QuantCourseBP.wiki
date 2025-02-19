## What is Git?

Git is a distributed version control system, which means that it gives us the possibility of working on the same code at the same time and merging these works smoothly. The source code that lives in Github is called the `remote repository`. Your project starts with cloning this remote repo to your own PC, which creates a local copy of it. 

The concept that Git introduced to parallelize the code development is the `branching` workflow. The central code lives on the so-called `master branch`. A branch is basically a series of code snippets or code changes that we put on each other like lego bricks, which we call as `commits`. I.e. a commit contains what changed compared to the previous state.

Each development is done on a so-called `feature branch`, which is branched out from master at a certain point of the commit history.

Working on this local copy doesn't effect the remote repository till you explicitly ask Git to do so. **One key takeaway** is that it's pretty hard to mess up things permanently in the repo, unless you know exactly how to do it. So don't be afraid of using Git.

Along the way, [Git Glossary](https://git-scm.com/docs/gitglossary) could be a good source to learn a bit of Git terminology.

### The structure of a Git project

* LOCAL repository:
This is the local copy of the remote

<img src="https://github.com/QuantCourseBP/QuantCourseBP/assets/124628442/411437b7-ced0-48d4-9098-c24d8fc9506b" width="800">

### The most important Git commands

Here are the most frequently command of Git.


