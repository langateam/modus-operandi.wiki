## Development Processes

### 1. Source Control
We use github for source control, always. All repositories must contain the following:

#### a. README
The README contains the project name, a description of what it does and how it is used, and instructions on how to setup/build the project.

#### b. Continuous Integration
All projects must be integrated with either TravisCI or CircleCI. TravisCI should be preferred for open-source projects. CircleCI is preferred for closed-source projects.

#### c. The License
If the project is open-source, it should contain an MIT license file in the root of the repository, and/or a declaration of the license in the README.

### Task Management
Tasks should be accomplished via [Github Flow](https://guides.github.com/introduction/flow/). Namely,
1. All work is done on branches (preferably on a local fork)
2. Submit a Pull Request to `master` once a task is complete
3. Testing/review is done on PR
4. PR is merged into `master`, associated issues are closed (https://help.github.com/articles/closing-issues-via-commit-messages/)

#### a. Public Projects
Public projects use Github issues for task management and issue tracking. A sensible labeling system should be implemented for issues, and the roadmap should be represented by Milestones.

#### b. Commercial Projects
Private/Commercial projects use Zenhub to provide enhanced project management capabilities which augment the built-in Github issue tracker. The client should be given access to the source code and issue tracker, and encouraged to participate therein.



