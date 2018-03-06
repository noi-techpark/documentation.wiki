# AWS and Jenkins Config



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


# New Projects 
- Jenkins: use `Pipeline` for simple projects, and `Multibranch Pipeline` for complex ones.
  - Credentials: idm-jenkins, owner: idm-suedtirol, repository: liegenschaften... 
  - by Jenkinsfile: give the scriptpath (=path on git)
	
_NB: Use `https://github...` address for all projects, so that you can use username + password for authentication._