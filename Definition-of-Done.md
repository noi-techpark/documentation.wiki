_NB: This is just a collection of ideas about our definition of done, and other general workflows, that are also part of the definition, because the should be checked as well... Please update as you prefer!_

# Shortcut
- Check Acceptance Tests of the User Story itself (Should be defined already, put by the developer or product owner during the sprint)
- Documentation 
  - present? 
  - understandable? (Do I need to ask developers for help, or is it possible to do everything from documentation alone?) 
  - Any dead links while testing (if time)
- User story: closed? Ready to release? 
- Developer specific 
  - Unit tests present, and running successfully?
  - Code comments 

## Documentation

### Documentation means...
- a `README.md` in markdown for each repository as short as possible, but with enough information to be useful for new developers. We should keep in mind, that the repository could be made public in near future.
- if necessary a `doc` folder with additional material, such as PDF documents, drawings, etc.
- if tutorials and other more complex documents with hypertext links are necessary, we should use the WIKI functionality of Github

### Sections to be added to the `README.md`
- Title
- Short description what this repository contains (Why does it exist?)
- define how to get started (from zero to a running instance)
- how to build things
- how to setup a simple test (locally if possible)
- some links to existing documentation within our Github repository, or external resources.

### When do we write documentation?
 - if simple enough, just write a title and a short sentence to communicate what this repository is about
 - if complex + existent, update it, check links (if you have time), add missing sections (see above)
 - if complex + non-existent, write a new one with all relevant sections (see above)

> We should create a template to be filled for each new project.


## For developers

### Code comments
- Write them for complex parts only
- Write what + why, not how

### Github
- `.gitignore` should be updated
- issue template
- how to contribute
- license 
- CI
- Security
- development and master branch


## For Testers
- try to reproduce and test without the help of the original author
- if possible, the product is well documented or at-best self-explanatory
- if not, we should improve documentation
