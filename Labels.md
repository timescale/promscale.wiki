The following is the list of labels we use the descriptions. The basic structure
is taken from the Prometheus project: https://github.com/prometheus/prometheus/wiki/Label-Names-and-Descriptions but some labels are added/deleted.



| *LABEL NAME*             |               Meaning                             |
|:-------------------------|:--------------------------------------------------|
| *COMPONENT LABELS*       |                                                   |
| component/api.           | Related to the provided API                       |
| component/write          | Related to writing data.                          |
| component/read           | Related to reading data.                          |
| &nbsp;                                                                       |
| *KIND LABELS*            |                                                   |
| kind/bug                 | A confirmed bug in Prometheus.                    |
| kind/cleanup             | For refactorings, removing old config/flag, etc.  |
| kind/testing             | Testing changes                                   |
| kind/documentation       | For missing/old docs.                             |
| kind/enhancement         | For feature requests.                             |
| kind/more-info-needed    | When we require info from author, for reproducing the bug, etc.|
| kind/question            | For questions related to usage/best practices. Best asked in mailing-list. |
| &nbsp;                                                                       |
| *PRIORITY LABELS*        |                                                   |
| priority/P0              | Next one or two releases.                         |
| priority/P1              | Next 3 months.                                    |
| priority/P2              | Next 6-8 months.                                  |
| priority/P3              | Nice to have but no timeline.                     |
| priority/Pmaybe          | Still under discussion, not accepted yet.         |
| &nbsp;                                                                       |
| *Misc. Labels*           |                                                   |
| help-wanted              | We really want this feature but don't have the time to do it. Will accept/mentor contributions.             |
| wont-fix                 | Issues/Feature requests that are anti-patterns or out of scope..   |