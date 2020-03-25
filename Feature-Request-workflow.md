1. [Triage - Feature Request board](#triage_-_Feature_Request_board)
   1. [Workflow](#Workflow)
   1. [Needs to triage](#NEEDS_TO_TRIAGE)
   1. [In discussion](#IN_DISCUSSION)
   1. [In Future](#IN_FUTURE)
   1. [Up Next](#UP_NEXT)
   1. [Not going to do](#NOT_GOING_TO_DO)

2 [Communication](#communication)
***

For a better control and organization every feature request - doesn't matter the source - should be centralized in the same place. 

The Issues Page of this repository will be the system for receiving requests by filling up a **Feature Request**.
The [Feature Request template](https://github.com/ecureuill/SELIProject/blob/master/.github/ISSUE_TEMPLATE/FEATURE_REQUEST.md) should be updated to encompass information that will better fits the needs of the _Writers team_.

# Feature request workflow
[![Video of Feature Request workflow](https://docs.google.com/drawings/d/e/2PACX-1vSkxPuDCby4U0nfHHXomJ1GTu73Gh6arj_soeUNS4RXg_LWmtSdPRzmz5gZj53pPTR33lAsIraoFSqd/pub?w=637&h=419)](https://drive.google.com/file/d/1zw86W8GLn81kNzUaW3y7UD82bv16msr2/view?usp=sharing)

# Triage - Feature Request board

To triage all feature requests, all items labeled as *Feature Request* wiLl be automatically assigned to [**Triage - Feature Requests** Project Board](https://github.com/ecureuill/SELIProject/projects/3)

## Workflow

The board kanban
NEEDS TO TRIAGE | IN DISCUSSION | IN FUTURE | UP NEXT | NOT GOING TO DO
|----------------|---------------|-----------|---------|--------------|
Nearly created requests goes here | Requests in analyse by team | Accepted requests but backlogged | Accepted requests | Rejected requests

### NEEDS TO TRIAGE
Every request starts here. 

### IN DISCUSSION
A member team will move the card to **IN DISCUSSION** when he starts to work on it. 

- First level triage
  - **Discard** if it's a *bug/issue*. Add one of the bug-specific labels ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [bug](https://github.com/ecureuill/SELIProject/labels/bug) ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [bug in next release](https://github.com/ecureuill/SELIProject/labels/bug%20in%20production) ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) [issue](https://github.com/ecureuill/SELIProject/labels/issue). Remove label *Feature Request*. Remove from project board.
  - **Discard** if it's a *question*. Add the label ![#d876e3](https://placehold.it/15/d876e3/000000?text=+) [question](https://github.com/ecureuill/SELIProject/labels/question). Remove label *Feature Request*. Remove from project board.

- It's a good idea keep the analyse on the commentaries
  - Log history.
  - Open discussion to colleagues, contributors and stakeholders
  - Use of reaction feature could help to feel how the community feel about the proposed feature
  - Transparency for the requester 

- Somethings to take in account for the decision (needs to update for the SELI context): 
  - Does it align with our mission?
  - Does it complement major innovation themes in the pipeline?
  - How many user will it positively affect?
  - How hard is to build? Will it fit in with the current work load?
  - is it a new feature or a enhancement? Add label  ![#a2eeef](https://placehold.it/15/a2eeef/000000?text=+) [enhancement](https://github.com/ecureuill/SELIProject/labels/enhancement)

- At the end of the analyse process
  - Closes the feature request if it's not approved
  - If it's approved, 
    - Define the urgency level and updates the title to start with [A|B|C]
      - [A] Urgent and Important - DO NOW (Minimum Viable Product)
      - [B] Important but not Urgent - PLAN 
      - [C] Urgent but not Important - MAYBE THIRD PARTY?
    - Add a module label and a role label
    - Move to **IN FUTURE** or **UP NEXT** lists

### IN FUTURE
_B and C level probably goes here._

Feature request in this list are backlogged. When the team decides that it is going to be a good idea to include the feature in a next release, the feature should be moved to **UP NEXT** list. 

NOTE: Order the list by _urgency level_

### UP NEXT
_A level features request should probably goes here._

Feature request in here are going to be included in next releases. 
This is a wait list for *Feature Specification*

NOTE: Order the list by _urgency level_

### NOT GOING TO DO
Requests in this list have been rejected.

# Communication
Don't ignore! Give some answer to the requester.
