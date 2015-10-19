## QA (Quality Assurance)

This article covers the QA process that projects must go through in order to be considered for production deployment. Interestingly, Quality Assurance has more TLAs (Three-Letter Acronyms) than any other topic.

### CI (Continuous Integration)

All projects must integrate with some form of CI. The hosted services, TravisCI and CircleCI are preferred. The application should defined a number of automated tests that each PR must pass in order to be merged into `master`.

| ![](https://cloud.githubusercontent.com/assets/1009114/10568614/9a1e041c-75e8-11e5-96de-2e52fe9b0e0f.png) | ![](https://cloud.githubusercontent.com/assets/1009114/10569071/ccc126aa-75ee-11e5-9277-16795f2cf66e.png)
|:---|:---|
| An example of a PR that passes all tests | The CI build history of a project |

### UAT (User Acceptance Testing)

Once the application is deployed to the staging environment (either from `master`, or a PR via Heroku Review Apps), the user is tasked with reviewing the functionality implemented in the previous sprint and providing feedback.