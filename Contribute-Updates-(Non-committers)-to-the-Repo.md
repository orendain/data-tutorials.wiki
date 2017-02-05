## Introduction

If you're a user who's looking to contribute a new tutorial to **Big Data Tutorials** repository or a fix for a tutorial, then you've found the right page!

## Prerequisites

- Experience with Github. If folks lack this experience, Appendix A has plenty of resources to help you get up to speed.

## Outline

- Process to Contribute to Big Data Tutorials Repo
- 1\. Fork Big Data Tutorials Repo
- 2\. Create a New Tutorial (Case)
- 3\. Fix Issues with Existing Tutorials (Case)
- 4\. Contribute Updates to the Repository
- 5\. Committer Reviews Your Submission
- Summary
- Appendix A: New to Github?

## Process to Contribute to Big Data Tutorials Repo

The steps will be explained with the assumptions you know how to use github. If you are not familiar with github, head to the Appendix A, which has links to resources to help you get up to speed with this version control system. Else, continue to follow the steps below.

### 1\. Fork Big Data Tutorials Repo

**Fork** the repository or open it in Github Desktop: `hortonworks/big-data-tutorials`

### 2\. Create a New Tutorial (Case)

We recommend you download one of our **Tutorial Demo Template Zip Packages**. There are two packages: one for folks who want to create a single tutorial, the other for creating a tutorial series.

### 2.1 Download Tutorial Demo Zip Packages

### Folks interested to Build Tutorial Series (Case 1)

**Example template for Tutorial Series** includes all necessary folders (assets, images, data), tutorial intro file and 1 generic tutorial file that can be copied to acquire the necessary amount of tutorials in your series. You can also create a concepts tutorial since the page structure is similar to the rest of the procedure tutorials.

Download our **Tutorial Series Starter Package**:

~~~bash
wget LINKME(/community/tut-series-demo-template.zip)
~~~

### Folks interested to Build One Tutorial (Case 2)

**Example template for One tutorial** includes all necessary folders

~~~bash
wget LINKME(/community/tut-demo-template.zip)
~~~

If you're not familiar with our structure for writing tutorials, visit [How to Develop a Tutorial](https://github.com/orendain/tutorials/wiki/How-to-Develop-a-Tutorial).

### 2.2 Place Tutorial into Appropriate Location

Name the folder to your liking. 

**Case 1:** If you are a member of Hortonworks Inc. or the community, move the tutorial to your forked repo in location under:

~~~bash
big-data-tutorials/tutorials/hortonworks
~~~

**Case 2:** Companies who are partners of Hortonworks Inc and build tutorials should place them to folder:

~~~bash
big-data-tutorials/tutorials/partner
~~~

### 3\. Fix Issues with an Existing Tutorial (Case)

As you finish making updates(fixing bugs, adding enhancements, updating hdp/hdf version) to existing tutorial, verify that your tutorial updates satisfy the **contributor checklist**:

- [ ] Issue (a.k.a task) created specifying tutorial needs to be updated for new platform version or bug(s) fixed

- [ ] On your local machine in the forked repo, you made updates necessary for the tutorial 

- [ ] Any images, datasets, or scripts are present in `/assets/` folder for the tutorial that was modified

- [ ] You've successfully completed the tutorial with your fixes at least once

- [ ] **Referenced the issue number** in the commit message

### 4\. Contribute Updates to the Repository

Once you are done making your changes to the repository, submit a **pull request** to the `master` branch of our `big-data-tutorials` repository using your forked repository. The `master` branch has the latest updates on all our projects.

### 5\. Committer Reviews Your Submission

Once your submission checks out fine with no bugs, the committer will merge your updates to our repository's `master` branch.

## Summary
You now know the process on how to contribute updates to our Big Data Tutorials Repo and how those updates are merged.

You also learned about the overall tree structure of the tutorial repository. If you are a contributor from the community, dump tutorials into the `tutorials/hortonworks` folder. If you are a partner of Hortonworks Inc, dump tutorials into `tutorials/partner`. 

The Big Data Tutorials community team has two tutorial demo zip packages for folks who want to create one tutorial or a tutorial series.

## Appendix A: New to Github?

If you are new to github, below is list of references to learn how to use github on the web from getting started with version control technology to contributing to open source projects. These references should help you to build the necessary fundamentals, so you know how to fork repositories, submit pull requests and file bugs.

### Learn Github Process on Web (Option 1)

1\. Learn to get started with Github, visit [Hello World](https://guides.github.com/activities/hello-world/)

2\. Learn to contribute to open source projects, visit [Contributing to Open Source on Github](https://guides.github.com/activities/contributing-to-open-source/)

3\. Learn how to contribute to open source projects with forking, visit [Forking Projects](https://guides.github.com/activities/forking/)

4\. Learn to keep track of tasks, enhancements, and bugs(issues) for open source projects, visit [Mastering Issues](https://guides.github.com/features/issues/)

You can also contribute to github projects on the web from your computer using Github Desktop.

### Learn Github Process on Github Desktop (Option 2)

Github Desktop is a way for you to make changes to open source projects on your local machine and contribute those updates to the web. Github Desktop is a substitute for git, you can use the graphic interface in place of CLI.

For a quick reference for getting started with Github Desktop, visit [Getting Started with Github Desktop](https://help.github.com/desktop/guides/getting-started/)