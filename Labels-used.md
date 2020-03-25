- [Features](#features)
  - [Features Workflow](#features-workflow)
- [Bugs](#bugs)
  - [Priority](#priority)
  - [Type of resolution](#type-of-resolution)
  - [Type of error](#type-of-error)
  - [Documentation](#Documentation)
- [General](#general)
  - [Modules](#modules)
  - [Blocked](#blocked)
***


This repo leverages a large set of labels to help the core team understand the priority of issues as well the area in which the issues apply.  Some of the labels are intended to be singular (for example, each issue can only have one priority), while others can overlap (an issue might involve both the Compilers team as well as the IDE team, at least initially).  It’s important to understand how these labels are used by the team at SELI to understand not only the state of issues, but also to verify that the issue you’ve encountered (or the feature you’re about to write) isn’t already in the database.

# FEATURES

The following labels are feature-specific:

- ![#e99695](https://placehold.it/15/e99695/000000?text=+) [Feature Request](https://github.com/ecureuill/SELIProject/labels/Feature%20Request)
- ![#e99695](https://placehold.it/15/e99695/000000?text=+) [Feature Story](https://github.com/ecureuill/SELIProject/labels/Feature%20Story)
- ![#e99695](https://placehold.it/15/e99695/000000?text=+) [Feature Specification](https://github.com/ecureuill/SELIProject/labels/Feature%20Specification)
- ![#e99695](https://placehold.it/15/e99695/000000?text=+) [Feature Design Note](https://github.com/ecureuill/SELIProject/labels/Feature%20Design%20Notes)

Features which are approved will eventually have **Feature Specifications** defined for them, either in the issue itself or in a separate (linked) issue.  Similarly, **Design Notes** may be created for the feature if the design isn’t trivial.

- ![#a2eeef](https://placehold.it/15/e99695/000000?text=+) [Enhancement](https://github.com/ecureuill/SELIProject/labels/enhancement)

## Features Workflow
The following labels are used to track features through their lifecycle

- ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) [0 - Backlog](https://github.com/ecureuill/SELIProject/labels/0%20-%20Backlog)
- ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) [1 - Planning](https://github.com/ecureuill/SELIProject/labels/1%20-%20Planning)
- ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) [2 - Ready](https://github.com/ecureuill/SELIProject/labels/2%20-%20Ready)
- ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) [3 - Working](https://github.com/ecureuill/SELIProject/labels/3%20-%20Working)
- ![#e99695](https://placehold.it/15/aaaaaa/000000?text=+) [4 - In Review](https://github.com/ecureuill/SELIProject/labels/4%20-%20In%20Review)

A feature will initially end up on the **Backlog**, and may gradually make its way through **Planning**.  At some point, it may be **Ready** to implement.  The assigned developer will start **Working** on the change, and finally put it **In Review** when ready to submit a PR for review.  (Only one of these progress labels should be on the issue at any time.)

# BUGS

The following labels are bug-specific:

- ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [bug](https://github.com/ecureuill/SELIProject/labels/bug)
- ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [bug in next release](https://github.com/ecureuill/SELIProject/labels/bug%20in%20production)
- ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [issue](https://github.com/ecureuill/SELIProject/labels/issue)

## Priority


- ![#ff5c00](https://placehold.it/15/ff5c00/000000?text=+) [!0 - critical bug](https://github.com/ecureuill/SELIProject/labels/%210%20-%20critical%20bug)Bugs that are mission critical to the core functionality of the application and for which there are no workarounds. These bugs absolutely must be fixed before the customer can release the app to the public.
- ![#ff8106](https://placehold.it/15/ff8106/000000?text=+) [!1 - high bug](https://github.com/ecureuill/SELIProject/labels/%210%20-%20critical%20bug)Bugs that are related to the core functionality of the application, but don’t have to be fixed before product launch. However, these bugs should be fixed in the first available patch or release after launch.
- ![#fec34d](https://placehold.it/15/fec34d/000000?text=+) [!2 - medium bug](https://github.com/ecureuill/SELIProject/labels/%210%20-%20critical%20bug)
Bugs that do not affect any critical user functionality.
- ![#87f776](https://placehold.it/15/87f776/000000?text=+) [!3 - low bug](https://github.com/ecureuill/SELIProject/labels/%210%20-%20critical%20bug)Bugs that do not interfere with core functionality and are just annoyances that may or may not ever be fixed.

## Type of resolution
The labels define how a bug was resolved when the issue was closed:

- ![#cfd3d7](https://placehold.it/15/cfd3d7/000000?text=+) [By Design](https://github.com/ecureuill/SELIProject/labels/by%20design)   The behavior reported in the issue is actually correct.
- ![#cfd3d7](https://placehold.it/15/cfd3d7/000000?text=+) [Duplicate](https://github.com/ecureuill/SELIProject/labels/duplicate) An earlier issue is already tracking this behavior (the developer resolving a duplicate should link to the other issue in the text).
- ![#cfd3d7](https://placehold.it/15/cfd3d7/000000?text=+) [Fixed](https://github.com/ecureuill/SELIProject/labels/fixed)
- ![#cfd3d7](https://placehold.it/15/cfd3d7/000000?text=+) [Not Reproducible](https://github.com/ecureuill/SELIProject/labels/not%20reproducible)  The developer couldn’t reproduce the bug.
- ![#ffffff](https://placehold.it/15/cfd3d7/000000?text=+) [Won’t Fix](https://github.com/ecureuill/SELIProject/labels/wontfix) A real bug, but Triage feels that the issue is not impactful enough to spend time on.

## Type of error

- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [a11y|**Accessibility fault**](https://github.com/ecureuill/SELIProject/labels/%5Ba11y%5D) Accessibility related functionality is broken
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [API|**API Bug**](https://github.com/ecureuill/SELIProject/labels/%5Bapi%5D) API is broken or invalid response is coming.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [APP|**Application Crash**](https://github.com/ecureuill/SELIProject/labels/%5Bapp%5D) Mobile apps are the biggest source of this bug. Some of the functions that can lead to crash of the application. These needs to be identified as early as possible and needs to be rectified.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [BROWSER|**Browser Compatibility**](https://github.com/ecureuill/SELIProject/labels/%5BBROWSER%5D) Sometimes latest updates are available and the program may not be compatible with the same.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [CALC|**Calculation bugs**](https://github.com/ecureuill/SELIProject/labels/%5Bcalc%5D) improper logic for calculation. The bright example of such an error is the lost Mars Climate Orbiter. Such situation happened because there were used English units in the metric system.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [COMM|**Communication issues**](https://github.com/ecureuill/SELIProject/labels/%5BCOMM%5D) The process of user’s communication with the product may be impossible because of this type of errors, for example, the guide is unavailable or the notifications are not shown.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [Compatibility](https://github.com/ecureuill/SELIProject/labels/%5BCompatibility%5D) Violation of forwards/backwards compatibility in a design-time piece.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [FLOW|**Control flow bugs**](https://github.com/ecureuill/SELIProject/labels/%5BFLOW%5D) the violation of the sequence of actions.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [DB|**Database Bugs**](https://github.com/ecureuill/SELIProject/labels/%DB%5D) If Data in the data base is not getting refreshed \ updated \ deleted or edited
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [FUNCTIONAL|**Functional Bugs**](https://github.com/ecureuill/SELIProject/labels/%5BFUNCTIONAL%5D) The improper system behavior or enabled product features.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [FLOW|**Control flow bugs**](https://github.com/ecureuill/SELIProject/labels/%5BFLOW%5D) Relates to design of the Interface. It is either related to the Application Form
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [GUI|**GUI Related Bugs**](https://github.com/ecureuill/SELIProject/labels/%5Bgui%5D)
Reports of the application. Also Page Layout issue on Various Screen Sizes can be come under this definition
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [ERRORS|**Improper handling of the errors**](https://github.com/ecureuill/SELIProject/labels/%5Berrors%5D) if something goes wrong, the user should get the proper and clear notification. Its text should be short and contain all necessary information about the nature of the error and the ways of its possible removal.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [l10n|**Localization**](https://github.com/ecureuill/SELIProject/labels/%5Bl10n%5D) localization related problems
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [CMD|**Missing commands**](https://github.com/ecureuill/SELIProject/labels/%5Bcmd%5D) some expected commands are omitted in the system.
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [SYNTACTIC|**Syntactic bugs**](https://github.com/ecureuill/SELIProject/labels/%5BSYNTACTIC%5D) the grammar mistakes or misspelled words and sentences used in product GUI. 
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [SYS|**System Related bugs** ](https://github.com/ecureuill/SELIProject/labels/%5BSYS%5D) Any program which is not compatible with the Operating system, Hardware or the environment can lead to system related bugs
- ![#fcbfd5](https://placehold.it/15/fcbfd5/000000?text=+) [SSP|**Software Service Pack**](https://github.com/ecureuill/SELIProject/labels/%5BSSP%5D) In case new updates are available in the system and application is not compatible with the new updates can lead to these bugs

## Documentation
 
- ![#0075ca](https://placehold.it/15/0075ca/000000?text=+) [Documentation](https://github.com/ecureuill/SELIProject/labels/%5BSSP%5D) should be considered an issue type just like bugs and features.  The label is not intended to be applied to bugs or features that need documentation; rather, it is applied to a separate issue that *tracks* the documentation of the feature or a bug for which it was created and to which it is linked.

The label applies to both new documentation and to documentation that requires changes.

# GENERAL
The following labels apply to both feature requests and bugs.

## Modules

Generally, only one **Modules** label should be used, with bugs or features being split into two issues if boundaries are crossed. This allows the team managers to easily filter on the bugs that their team owns and track their progress against them.

- ![#d3b5fc](https://placehold.it/15/d3b5fc/000000?text=+) [authoring](https://github.com/ecureuill/SELIProject/labels/%7Bauthoring%7D)
- ![#d3b5fc](https://placehold.it/15/d3b5fc/000000?text=+) [storytelling](https://github.com/ecureuill/SELIProject/labels/%7Bstorytelling%7D)
- ![#d3b5fc](https://placehold.it/15/d3b5fc/000000?text=+) [fileUploader](https://github.com/ecureuill/SELIProject/labels/%7BfileUploader%7D)

## Blocked

- ![#c11780](https://placehold.it/15/c11780/000000?text=+) [blocked](https://github.com/ecureuill/SELIProject/labels/%7B%7D) Progress on the issue is **Blocked**, either due to waiting for another code change, or possibly on customer feedback, or some other thing not fully under the control of the assignee.  The issue will contain text as to why it’s blocked.

- ![#0e7f7f](https://placehold.it/15/0e7f7f/000000?text=+) [Need more info](https://github.com/ecureuill/SELIProject/labels/need%20more%20info) The issue lacks enough info to make progress on it (e.g. spec data for a feature, repro steps for a bug).  The developer will attempt to contact the person opening the issue to get more info.  After some reasonable amount of time, if the issue creator does not respond, the issue will be closed (and resolve as **“Not Reproducible”** if a bug). 

- ![#008672](https://placehold.it/15/008672/000000?text=+) [Help wanted](https://github.com/ecureuill/SELIProject/labels/help%20wanted)