- [The development cycle](#The-development-cycle)
  - [TO-DO](#TO-DO)
  - [IN PROGRESS](#IN-PROGRESS)
  - [CODE REVIEW](#CODE-REVIEW)
    - [Pull Request](#Pull-Request)
  - [Done](#done)
    - [Bug resolutions](#Bug-resolutions)
- [Git Structure](#Git-Structure)
  - [Master branch](#Master-branch)
  - [Develop branch](#Develop-branch)
  - [Feature branches](#Feature-branches)
  - [Release branch](#Release-branch)
  - [Hot-fix branch](#Hot-fix-branch)
- [Development Cycle and Gitflow](#Development-Cycle-and-Gitflow)
******************

_In this page, Bugs Features will be called "item"._

# The development workflow

Watch the video
[![Video of Development workflow](https://docs.google.com/drawings/d/e/2PACX-1vSkxPuDCby4U0nfHHXomJ1GTu73Gh6arj_soeUNS4RXg_LWmtSdPRzmz5gZj53pPTR33lAsIraoFSqd/pub?w=637&h=419)](https://drive.google.com/file/d/1EEZUgE5cb74sNgqyPMM__b3QXWlUIQKx/view?usp=sharing)

## Support kanban boards

* [DEVELOPMENT CYCLE](https://github.com/solex2006/SELIProject/projects/9) for developers.
* [FUNCTIONALITY TEST](https://github.com/solex2006/SELIProject/projects/10) for testers.
* [PULL REQUEST CYCLE](https://github.com/solex2006/SELIProject/projects/11) for reviewers.

## Work Status
### TO-DO
Work that has not been started.
Labeled as ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) **2 - Ready**

#### Work precedence
Developers should use Priority to manage their work precedence. This tasks queue is strict. If an Immediate defect is still open, no work on Urgent (nor lower) defects should be started. In case a lower priority defect fix is required, its priority should be raised to meet this criteria.

In case of two or more items with same priority, the higher severity has to be addressed first.

### IN PROGRESS
Work that is actively being looked at by the team 
Labeled as ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) **3 - Working**

Developer should select one item from [TO-DO list](https://github.com/solex2006/SELIProject/projects/9#column-8450588) and move to [CODING list](https://github.com/solex2006/SELIProject/projects/9#column-8450592) to start work on it. When developer finished to code, should move the item to [CODED list](https://github.com/solex2006/SELIProject/projects/9#column-8452345).

### CODE REVIEW
Work that is completed, but awaiting review, is moved to [CODED list](https://github.com/solex2006/SELIProject/projects/9#column-8452345)
Labeled as ![#008672](https://placehold.it/15/008672/000000?text=+) **need tester**.

Once a Functionality test starts, the status label changes to ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) **4 - In Review**.

If test outcome is a failure, the label ![#e4e669](https://placehold.it/15/e4e669/000000?text=+) **failed** is added, otherwise the label ![#9af4a9](https://placehold.it/15/9af4a9/000000?text=+) **passed** is added. In both case, a comment is added to alert developer about the outcome.

#### Pull Request
When the item pass in functionality test, the developer should open a Pull Request and ask for a revision. 

It's important to reference the item in the pull request, using the [Linked Issues](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords), so the items will be automatically closed when the pull request is merged.

**Reviewer comments and requests**

Reviewers can submit feedback in form of commentaries or explicitly request changes in code to approve the PR. 
It's important that the developer watch the PR process to answer the feedback or review requested changes.  

### DONE
Work that is completely finished and meets the team's definition of done.

After the PR is approved, it should be merged and the item will be close automatically.
The item will be moved to [MERGED list](https://github.com/solex2006/SELIProject/projects/9#column-8450595)

####  Bug resolutions
When a is closed, it must be labelled with a resolution-specific label

- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) **resolution:Fixed**
- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) **resolution:Not Reproducible**

# Git Structure
### Master branch
* branch: master 
* deploy: seli.uazuay.edu
* environment: production

In this branch we keep the code version of production.
The master branch stores the official release history
It's also convenient to tag all commits in the master branch with a version number.

### Develop branch
* branch: dev
* deploy: dev.seli.uazuay.edu
* environment: development

In this branch we keep all new features that are fully implemented.
This branch is branched off master branch.

```git
git branch develop
git push -u origin develop
```

### Feature branches

* branch: [topic-branch] 
  * name convention: feature/[feature index] 
* deploy: topic.seli.uazuay.edu.ec
* merge: dev

A temporary branch for each feature's development cycle.
This branch is branched off from develop branch.

```
git checkout develop
git checkout -b feature/10
```

When the feature is complete (implemented and tested), this branch is merged back to dev branch.

```
git checkout develop
git merge feature/10 --no-ff
git branch -D feature/10
```

### Release branch
 
* branch: [release-branch] 
  * name convention: next/[version]
* deploy: next.seli.uazuay.edu.ec

In this branch we keep the features for the next release.
On this branch no new features can be added. Only bug fixes, documentation generation, and other release-oriented tasks should go in this branch.
This branch is branched off from develop branch.

```
git checkout develop
git checkout -b next/2.0.0
```

Once it's ready to ship, the release branch gets merged into master and tagged with a version number. In addition, it should be merged back into develop, which may have progressed since the release was initiated.

```
git checkout master 
git merge --no-ff next/2.0.0
git tag -a 2.0
git checkout dev 
git merge --no-ff next/2.0.0
git branch -D  next/2.0.0
```

### Hot-fix branch
* branch: [hotfix-branch] 
  * name convention: hotfix/[version]
* deploy: fix.seli.uazuay.edu.ec

A temporary branch for bug fixes. 
This branch is branched off from master branch.

```
git checkout master
git checkout -b hotfix/1.2.0
```
This branch is merged back on master and develop (or the current release branch), and master should be tagged with an updated version number.

```
git checkout master
git merge hotfix/1.2.0
git tag -a 1.2
git checkout dev (or next if exists one)
git merge hotfix/1.2.0
git branch -D hotfix/1.2.0
```

## Development Cycle and Gitflow


![fluxogram of master-branch workflow](https://docs.google.com/drawings/d/e/2PACX-1vRwExR7AMHwZXDN3DHJVi_OA6OBwyZElpQGayvZNjJ0fGfXQ-kP0mwjvgjNOYD0yiDi_i9bsFvM0lKg/pub?w=584&h=1033)

![Fluxogram of dev and next branches workflow](https://docs.google.com/drawings/d/e/2PACX-1vSLwq8r1UfY9iK2gYnVnZq6qA53a4frXZ2evZbeALeLCaWAEemEEF1f7shzfogtTjUl3nVZ4HWQQfFY/pub?w=1085&h=892)

![Fluxogram of development cycle workflow](https://docs.google.com/drawings/d/e/2PACX-1vTh7Zi-h6OiExDcdgeXKJN2oJTmjlDZb9khahPGTckFREdEDr0p8hTXOsiiTGz6YCnHH518Y37n5M7A/pub?w=959&h=972)
