1. [Triage instruction](#instruction)
1. [Workflow](#Workflow)
   1. [Needs to triage](#NEEDS-TO-TRIAGE)
   1. [In discussion](#IN-DISCUSSION)
   1. [In Future](#IN-FUTURE)
   1. [Up Next](#UP-NEXT)
   1. [Not going to do](#NOT-GOING-TO-DO)

2 [Communication](#communication)
***
For a better control and organization every feature request - doesn't matter the source - should be centralized in the same place. 

The Issues Page of this repository will be the system for receiving requests by filling up a **Feature Request**.
The [Feature Request template](https://github.com/solex2006/SELIProject/blob/master/.github/ISSUE_TEMPLATE/FEATURE_REQUEST.md) should be updated to encompass information that will better fits the needs of the _Writers team_

# Instruction

The goal here is to triage all features request, based on SELI Project's goals and technical decision. It's important to concentrate all feature idea in the same place (Github Issues Page).

- First level triage **Discard** if 
  - it's a *bug*. 
    - Labelled as ![#d73a4a](https://placehold.it/15/d73a4a/000000?text=+) **bug**
    - Remove label ![#e99695](https://placehold.it/15/e99695/000000?text=+) **Feature request**
    - Remove from project board.
  - it's a *question*. (If it's about a feature already implemented, maybe it's a question) 
    - Labelled as ![#bfdadc](https://placehold.it/15/bfdadc/000000?text=+) **question** 
    - Remove label ![#e99695](https://placehold.it/15/e99695/000000?text=+) **Feature request**
    - Remove from project board.
  - an earlier feature request is already tracking this behavior.
    - Link to the feature request
    - Close
 
- It's a good idea keep the analyse on the commentaries
  - Log history.
  - Open discussion to colleagues, contributors and stakeholders
  - Use of reaction feature could help to feel how the community feel about the proposed feature
  - Transparency for the requester 

- Somethings to take in account for the decision (needs to update for the SELI context): 
   - Does it align with our mission?
   - Does it complement major innovation themes in the pipeline? Add to a epic (milestone)
   - Feasibility: How technically possible is the feature given the resources and tools you currently have? Talk to your technical team members—back-end engineers, UI designers, and front-end developers—to understand what can be done (vs. what’s impossible or highly improbable).
   - Desirability: Do your customers actually want it? Use every available tool to understand whether this is something your users desire. That means talking to researchers, UX designers, marketers, and support, as well as going through any users tests and validation you may have already completed.
  - Viability: How does this feature relate to or support your overall strategy and the requirements of the market? Talk to relevant executives and other product managers to understand how this feature works in a bigger ecosystem—both your own (other features, strategies, and goals) and the industry as a whole (regulations, legal issues, financials).
  - [RICE Method](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/)
  - is it a new feature or a enhancement? Labelled as ![#a2eeef](https://placehold.it/15/bfdadc/a2eeef?text=+) **enhancement** 

- At the end of the analyse process
  - Closes the feature request if it's not approved and add a explanation comment.
    - if Triage feels that the feature is not impactful enough to spend time on. 
    - It's not a good idea
  - If it's approved, 
    - Define the priority
      * ![#fec34d](https://placehold.it/15/fec34d/000000?text=+) **P2 - High** 
      * ![#feb204](https://placehold.it/15/feb204/000000?text=+) **P3 - Normal**  
      * ![#ffd22b](https://placehold.it/15/ffd22b/000000?text=+) **P4 - Low**
    - Add a ![#c6d7ff](https://placehold.it/15/c6d7ff/a2eeef?text=+) [module label](https://github.com/solex2006/SELIProject/wiki/Labels-used#modules) and a ![#fbca04](https://placehold.it/15/fbca04/a2eeef?text=+) [role label](https://github.com/solex2006/SELIProject/wiki/Labels-used#modules) 
    - Move to [IN FUTURE](https://github.com/solex2006/SELIProject/projects/6#column-8450471) or [UP NEXT](https://github.com/solex2006/SELIProject/projects/6#column-8450473) lists

# Workflow
[![Video of Feature Request workflow](https://docs.google.com/drawings/d/e/2PACX-1vSkxPuDCby4U0nfHHXomJ1GTu73Gh6arj_soeUNS4RXg_LWmtSdPRzmz5gZj53pPTR33lAsIraoFSqd/pub?w=637&h=419)](https://drive.google.com/file/d/1zw86W8GLn81kNzUaW3y7UD82bv16msr2/view?usp=sharing)

To triage all feature requests, all items labeled as *Feature Request* wiLl be automatically assigned to [**Triage - Feature Requests** Project Board](https://github.com/solex2006/SELIProject/projects/6)

The board kanban
NEEDS TO TRIAGE | IN DISCUSSION | IN FUTURE | UP NEXT | NOT GOING TO DO
|----------------|---------------|-----------|---------|--------------|
Nearly created requests goes here | Requests in analyse by team | Accepted requests but backlogged | Accepted requests | Rejected requests

### NEEDS TO TRIAGE
Every request starts here. 

### IN DISCUSSION
A member team will move the card to **IN DISCUSSION** when he starts to work on it. Must assign.

### IN FUTURE
_ ![#feb204](https://placehold.it/15/feb204/000000?text=+) **P3 - Normal** and **P4** probably goes here._

Feature request in this list are backlogged. When the team decides that it is going to be a good idea to include the feature in a next release, the feature should be moved to **UP NEXT** list. 

NOTE: Order the list by _priority level_

### UP NEXT
_![#fec34d](https://placehold.it/15/fec34d/000000?text=+) **P2**  level features request should probably goes here._

Feature request in here are going to be included in next releases. 
This is a wait list for *Feature Specification*

NOTE: Order the list by priority level_

### NOT GOING TO DO
Requests in this list have been rejected.

# Communication
Don't ignore! Give some answer to the requester.
****
Source: https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/