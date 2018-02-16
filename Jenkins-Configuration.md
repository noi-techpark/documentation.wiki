# Configuration for GitHub projects

- On Jenkins: 
  - Install plugins for Git, GitHub, GitHub Branch Source Plugin, and the GitHub Pull Request Builder
  - Global credentials: set secret with id `GITHUB_API_TOKEN` and the token code as value for a global scope
  - Generate a global jenkins-github user to report back to GitHub and to retrieve source code
    - Credentials > Create new user: 
      ex., id=`jenkins-github-access-token`, username=_idm-jenkins_ (that is, the github username), password=_github-api-access-token_
- On Github: 
  - Generate a GitHub API token under developer settings
  - For each project go to Settings and...
    - enable the Jenkins web hook (Jenkins GitHub Plugin) under `https://<your-jenkins-server>/github-webhook/`
    - Enable it with `Active`
    - Protect branches that should accept commits only if tests pass 


# Simple Project / Pipeline
- Create a new project under Jenkins
  - Credentials: idm-jenkins, owner: idm-suedtirol, repository: liegenschaften... 
  - by Jenkinsfile: give the scriptpath (=path on git)

# Complex Project / Multibranch Pipeline


# fast notes and brainstorming 
1) Global user: Jenkins / Credentials / general idm-jenkins (=github username), password=access-token
2) Project / Multibranch pipeline 
	a) Github branch / choose credentials / owner idm-suedtirol (=github organization) / repository 
3) Github / Settings / Protect master branch / add checks 
	a) pr... / check Pull requests
	b) branch / check branches
	
	Use https://github... address for all projects