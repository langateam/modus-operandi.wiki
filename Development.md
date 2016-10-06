## Development Processes

### 1. Source Control
We use github for source control, always. All repositories must contain the following:

#### a. README
The README contains the project name, a description of what it does and how it is used, and instructions on how to setup/build the project.

#### b. Continuous Integration
All projects must be integrated with either TravisCI or CircleCI. TravisCI should be preferred for open-source projects. CircleCI is preferred for closed-source projects.

#### c. The License
If the project is open-source, it should contain an MIT license file in the root of the repository, and/or a declaration of the license in the README.

### 2. Task Management
Tasks should be accomplished via [Github Flow](https://guides.github.com/introduction/flow/). Namely,

1. All work is done on branches (preferably on a local fork)
2. Submit a Pull Request to `master` once a task is complete
3. Testing/review is done on PR
4. PR is merged into `master`, associated issues are closed (https://help.github.com/articles/closing-issues-via-commit-messages/)

#### a. Public Projects
Public projects use Github issues for task management and issue tracking. A sensible labeling system should be implemented for issues, and the roadmap should be represented by Milestones.

#### b. Commercial Projects
Private/Commercial projects use Zenhub or JIRA to provide enhanced project management capabilities which augment the built-in Github issue tracker. The client should be given access to the source code and issue tracker, and encouraged to participate therein.

### 3. Task Scheduling

#### a. Sprint Kickoff/Review meetings
Tasks are scheduled in groups called "sprints". A sprint is a schedule-able unit of calendar time, often 1 or 2 weeks, during which a pre-defined list of tasks is to be scheduled and implemented. A Kickoff/Review meeting review the progress of the previous sprint, and schedules work for the next sprint. This meeting will usually last more than 30 minutes, but should not last more than 60 minutes. Off-topic agenda items should be scheduled for a separate meeting.

#### b. Daily Standup Meetings
Pending client availability, we also will schedule a daily "standup" meeting. The standup meeting follows strict rules and are as follows:
1. Each person shares exactly the following information:
  - work done the previous day
  - work currently in progress
  - anything that is blocking/impeding progress
2. Each person talks for no more than 90 seconds.
Additional information can be shared in a separate meeting; occasionally, this can be during an extension of the standup meeting, and parties not interested in this information can leave the meeting at this time.

#### c. Task Lifecycle
| ![](https://cloud.githubusercontent.com/assets/1009114/10568611/9021f13a-75e8-11e5-93f9-585e138d23d8.png) |
|:---|
| This image shows the four stages of a "live" issue: Backlog, Todo, In Progress, Done |

##### 1. Backlog
Valid issues that have not yet been scheduled for implementation

##### 2. Todo
Once issues are scheduled for implementation, they are promoted out of the backlog into the "Todo" status. These issues should be prioritized.

##### 3. In Progreess
Issues that are currently being worked on

##### 4. Done
Issues that have been implemented, and a PR (Pull Request) with passing tests is pending. 

##### Closed
Issues can also be closed. Tasks that are completed, tested, and merged, are eventually closed. These are only re-opened if regressions occur. Issues can also be closed if they are invalid, or the client decides that the task in an issue is no longer needed. Any issue can be re-opened at any time.

| ![](https://cloud.githubusercontent.com/assets/1009114/10568615/9c74c91c-75e8-11e5-9189-d1237600c51e.png) | ![](https://cloud.githubusercontent.com/assets/1009114/10568614/9a1e041c-75e8-11e5-96de-2e52fe9b0e0f.png) |
|:---|:---|
| A list of outstanding pull requests, each with passing tests (green checkmark) | Each PR should include an automated test suite which must pass in order to be merged. This reduces occurrence of regressions. |
