AWS and Jenkins
===============

To have a common way to handle our git repositories with continuous integration in Jenkins we created this user-guide.
Enjoy! :wink:



Configuration for new projects
------------------------------

### On Jenkins
  - create a new folder for your project, name it by the project package, like if your website would be called `idm-suedtirol.com`, call it `com.idm-suedtirol.website`
  - inside the folder create 3 new items:
    - a multibranch pipeline for continuous integration
    - a pipeline for archiving or/and deploying on your test-server
    - a pipeline for archiving or/and deploying on your production-server

You obviously have the freedom to adapt and optimize your pipelines but please do not forget to document your changes, so that other devs have a chance to understand what you did and why.

### On Github: 
  - Go to `Settings` and `Integrations & servies`:
    - Add service `Jenkins (GitHub Plugin)` 
    - Jenkins hook url is `https://jenkins.testingmachine.eu/github-webhook/`
    - Enable it with `Active` and `Update service`
  - Go to `Branches`:
    - Protect branches that should accept commits only if tests pass 


## New Projects 
- Jenkins: use `Pipeline` for simple projects, and `Multibranch Pipeline` for complex ones.
  - Credentials: idm-jenkins, owner: idm-suedtirol, repository: liegenschaften... 
  - by Jenkinsfile: give the scriptpath (=path on git)


Configure Jenkins, Github and AWS
---------------------------------

**NB**: We need these steps solely for a first-time setup. Ignore this section, if you want to add a new project, or create a new pipeline.

### Jenkins setup
  - Install plugins from Jenkins web: Git, GitHub, GitHub Branch Source Plugin, and the GitHub Pull Request Builder
  - Global credentials: set secret with id `GITHUB_API_TOKEN` and the token code as value for a global scope
  - Generate a global `jenkins-github` user to report back to GitHub and to retrieve source code
    - Credentials > Create new user: 
      ex., id=`jenkins-github-access-token`, username=`_idm-jenkins_` (that is, the github username), 
password=`_github-api-access-token_`


### On Github: 
  - Generate a GitHub API token under developer settings
	
_NB: Use `https://github...` address for all projects, so that you can use username + password for authentication._