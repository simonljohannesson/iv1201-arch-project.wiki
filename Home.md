Welcome to the iv1201-arch-project wiki!
- [x] deploy - victor
- [x] frontend - victor 
- [x] backend
- [ ] docker
- [x] GitHub branches
- [x] What exist in the project
- [ ] how the project is developed
     - [x] issues backlog
     - [ ] architectural desicions
     - [ ] how db is set up (mentioned a bit in backend, but should also be mentioned in docker i think)
- [x] why does the project look like this (not a lot to say i think?)


# Project structure

## Branches
The project has two main branches. The `master` branch and the `dev` branch. `master` branch is the branch that is ready for deployment and the `dev` branch is the branch that is being developed. The developers have worked by creating a new branch for the feature that is being implemented and then creating a pull request for merging with `dev`, once the `dev` branch is considered mature enough it is merged into `master` and deployed.

## Structure of git repository
All of the project code is currently in one single git repository which is split into back end and front end. The architectural decision log is maintained in the README of the git repository. This Wiki is intended to hold information that may be important for developers that are working on the project.

## Backlog
The backlog of the project is a set of issues that are prioritized and then taken care of by the developers. An issue could be to implement a new feature, to fix a bug or anything in between. The once the issues have been designated to one or several developers it is marked as 'in progress' and once it is done it is marked 'done'.