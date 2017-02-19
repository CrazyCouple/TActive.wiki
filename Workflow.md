# Github
## Issues

* Create new issue and decide the category and label an issue with appropriate label (bug, task, research or draft)
* Create an issue with **draft** label if an issue should be discussed with other team members or an issue represents just an idea and should be finished in future.
* While working on **research** issue fill it with research/investigation results (links, pieces of code/info, images, diagrams, conclusions etc.) and create an appropriate wiki page with research results. 
* If there is an issue that depends on results of other issues mark an issue with **blocked** label and list all blocking issues.
* When start work with an issue label it with **in progress** label


## Milestones

Projects and Milestones which points to a specific release should have same name.

**Name convention:** Release x.y.z

Where x,y and z represented by [**Semantic Versioning**](http://semver.org) conventions (find in **Release vesioning**)

Mileston and project represent future release.

## Projects 

Projects and Milestones which points to a specific release should have same name.

**Name convention:** Release x.y.z

Where x,y and z represented by [**Semantic Versioning**](http://semver.org) conventions (find in **Release vesioning**)

Mileston and project represent future release.

Such a project has next columnts: 
* New
* Blocked 
* In Progress
* Done 

**New** column with new issues which a sorted by descending order so the top issues should be chosen first.

**Blocked** column contains issues which could not be started because they depends on the results of other issues.

**In Progress** column obviously represents issues which are currently implementing by some developers

**Done** column has issues the work on which are finished so issues are closed. 

# Development

## Release versioning 

Given a version number MAJOR.MINOR.PATCH, increment the:

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.
* Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

More information you can find here [**Semantic Versioning**](http://semver.org)

## Branching policy

Our branching policy is based on [Vincent Driessen's branching model.](http://nvie.com/posts/a-successful-git-branching-model/)

We have two main branches:
* master
* develop

**master** is the main and stable brach that contains production releases (each commit which represents a release is tagged using  [**Semantic Versioning**](http://semver.org))

**develop** contains a codebase for future release

As well there should be feature based branches.