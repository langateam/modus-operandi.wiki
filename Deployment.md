### Stages
Deployment occurs in three stages:

1. Development
2. Staging
3. Production

#### 1. Development

##### Description
Development or "dev" deployments are not subject to any QA guidelines. Local dev environments are considered dev deployments; any member of the team can deploy a dev version of the app for purposes of communication, debugging, or to test the deployment process itself.

In Heroku, dev deployments can be achieved through [Heroku Review Apps](https://devcenter.heroku.com/articles/github-integration-review-apps) which auto-deploy each Pull Request into a separate application.

##### Purpose
Development deployments are designed to offer the programmer a virtual environment to test and debug during development. It should not be used for any business purpose as it has no expectation of reliability.

#### 2. Staging (UAT)

##### Description
Staging deployments are subject to the same QA rules as production deployments, and the environment should be qualitatively-identical to production deployments. They may differ only in the scale/size of certain infrastructure elements, e.g. disk size, RAM, and so forth. Projects should be deployed to the staging environment approximately once per sprint.

##### Purpose
Staging deployments are provided to the client in order to elicit feedback from user testing. UAT, or User Acceptance Testing, is performed on staging deployments. There is no development cycle directly between staging and production; if the deployment is rejected, the development process resumes, and subsequent improvements are again deployed to staging. The deployment is promoted to production only after passing UAT.


#### 3. Production
Production deployments occur only in the following circumstances:
- initial release
- the staging deployment has passed UAT (user acceptance testing)

### Versioning
Occasionally it may be desirable to operate multiple deployments simultaneously within a particular stage, but which may contain variations. For example, a client who may want access to "bleeding edge" features to use in their business with minimal UAT, "alpha" and "beta" versions can be deployed to each deployment stage.

Each version is treated as a separate application with its own deployment lifecycle. 

#### Terminology

##### "alpha"
Alpha releases are tested only by any internal, automated integration/unit testing that runs as part of the project itself. The software in this stage may be missing features and contain obvious defects. Projects in 

##### "beta"
Beta releases are tested by automated integration/unit tests, are feature-complete, and are typically the result of an alpha release re-entering the development cycle for fixes/improvements.

### Services
The default and preferred hosting environment is Heroku.

#### Heroku
Heroku integrates with Github for automated deployment.

##### Heroku Pipelines

https://devcenter.heroku.com/articles/pipelines

Heroku Pipelines should be used to automatically deploy PRs to their own staging applications for integration and user testing.

| ![](https://cloud.githubusercontent.com/assets/1009114/10568613/96e3532e-75e8-11e5-9524-463378c20931.png) |
|:---|
| The list of currently active staging applications, auto-created for each PR |

##### Heroku Autodeployment

Heroku should auto-deploy `master` to the main staging application.

| ![](https://cloud.githubusercontent.com/assets/1009114/10568617/9efbbff6-75e8-11e5-9fbe-70037d3af522.png) |
|:---|
| The github deployment section of the Heroku application |

##### Production Deployments

Production deployments should never occur automatically. Github integration is okay, but a human being must press the button.

### Security

#### Credential Management

All credentials should be stored in environment variables. Privileges should be conferred by the machine or system that is running the code. Possession of the source code itself should never confer access to a system.

##### Resources:

- [dotenv](https://www.npmjs.com/package/dotenv) module
- [heroku environment config](https://devcenter.heroku.com/articles/config-vars#setting-up-config-vars-for-a-deployed-application)
- [linux environment variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps)
- node [process.env](https://nodejs.org/api/process.html#process_process_env)

#### npm packages
All new projects should use `npm init` to generate a new package.json. This will ensure that the syntax is correct and consistent, and that the module is private by default. If your project does not set `private: true` in the package.json file, that should be added immediately. This prevents inadvertent publishing of private modules and the information/credentials contained therein.