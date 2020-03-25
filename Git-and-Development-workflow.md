- [The development cycle](#The-development-cycle)
  - [TO-DO](#TO-DO)
  - [IN PROGRESS](#IN-PROGRESS)
  - [CODE REVIEW](#CODE-REVIEW)
    - [Functionality test](Functionality-test)
    - [Pull Request](#Pull-Request)
  - [Done](#done)
    - [Bug and issue resolutions](#Bug-and-issue-resolutions)
- [Git Structure](#Git-Structure)
  - [Master branch](#Master-branch)
  - [Develop branch](#Develop-branch)
  - [Feature branches](#Feature-branches)
  - [Release branch](#Release-branch)
  - [Hot-fix branch](#Hot-fix-branch)
- [Development Cycle and Gitflow](#Development-Cycle-and-Gitflow)
******************

_In this page, Bugs, Issues and Features will be called "item"._

# The development cycle
The board kanban [DEVELOPMENT CYCLE](https://github.com/ecureuill/SELIProject/projects/9)

## TO-DO
Work that has not been started

## IN PROGRESS
Work that is actively being looked at by the team 

Developer should select one item from TO-DO list and move to CODING list to start work on it. When developer finished to code, should move the item to CODED list.

## CODE REVIEW
Work that is completed, but awaiting review.

Use two kanban boards as support: [Functionality Test](https://github.com/ecureuill/SELIProject/projects/10) and [Pull Request Cycle](https://github.com/ecureuill/SELIProject/projects/11)

### Functionality test
A tester should select one item from CODED list to start work on it. 
Once the test is finished:
* If the solution fixes the bugs/issues or meets the feature specification, moves the card to SUCCESSFUL.
* if **does not**, moves the card to FAILED list, add a comment about the problem and remove from assigned.

A comment is automatic posted to alert developer about the status. 

### Pull Request
When the item pass in functionality test, the developer should open a Pull Request and ask for a revision. 

It's important to reference the item in the pull request, using the "Linked Issues".

- New PR is automatically added to TO-DO list waiting for the reviewers
- While PR is being revised, but doesn't receive the minimum quantity of approvals, it's moved to REVIEW IN PROGRESS
- If PR receive a "Request changes", it's moved to REVIEW IN PROGRESS   
If PR receive the minimum approval necessary to be accepted, it's moved to REVIEWER APPROVED list

**Reviewer comments and requests **

Reviewers can submit feedback in form of commentaries or explicitly request changes in code to approve the PR. 
It's important that the developer watch the PR process to answer the feedback or start to work on the changes (move item back to CODING list). 

## DONE
Work that is completely finished and meets the team's definition of done.

After the PR is approved, it should be merged and the item will be close automatically.
The item will be moved to 
MERGED

###  Bugs and issue resolutions
When a bug or issue is closed, it must be labelled with a resolution-specific label

- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Fixed](https://github.com/ecureuill/SELIProject/labels/resolution-Fixed)
- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Not Reproducible](https://github.com/ecureuill/SELIProject/labels/resolution-Not%20Reproducible)

With team growing-up its urgent to establish a workflow to keep consistency and productivity. 

The present workflow is based on GitFlow, where the use of dedicated branches for different environments (production and development) and support branches (topic-branch, hot-fix, next) allows the parallel development of new features and bugs/issues fixes without interfering with production environment. 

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
> feature/10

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



