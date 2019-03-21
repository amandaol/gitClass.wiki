# Feature Branch Workflow

* A branching model which isolates in-progress code from completed code.
* Master branch = completed code
    * Bug free, previously tested/reviewed/approved by other teammates
    * Benefit: supports continuous integration because it’s always ready to go
* All other branches = in-progress code
    * Called feature branches
    * One branch per feature
    * Benefit: you can relax: bugs are expected in feature branches, facilitates a conversation (code reviews, etc) on the code 
* Best suited for 
    * CI/CD release
    * Smaller, average size teams

![](http://www.amandaolsen.com/wp-content/pearson/feature%20branch%20workflow.png)

# Gitflow Workflow

A branching model, which is a variation of the Feature Branch Workflow, but is designed around a strict release schedule
Best-suited for
a scheduled-release cycle
larger projects

Branches
Master: stores the official release history, contains only the releases
Develop: acts as integration branch for features, contains complete history of the project
Feature: based off “develop” branch, where new code is developed
Release: based off the “develop” branch, contains changes ready to release
Hotfix: based off master branch, used to fix production bugs

![](http://www.amandaolsen.com/wp-content/pearson/gitflow%20workflow.png)

# Forking Workflow

A repo model where each contributor has a public and private repo, and where only the owner of origin decides when contributions can be added to origin.

The branching model is typically based off the Gitflow workflow. 
Best-suited for
Large, organic teams (including untrusted third-parties) to collaborate securely.
Public open-source projects

![](http://www.amandaolsen.com/wp-content/pearson/forking%20workflow%20edited.png)

# And which workflow is the best?

The one that fits your goals, constraints, and culture best.
How many workflows are there?
As many as there are people.
Is there a right and wrong?
Nope!
But there’s a better and worse.