## Introduction

An overview of specific criteria to follow when writing tutorials, how to download and use our demo tutorial template. We want the community to have the easiest time contributing tutorials.

## Prerequisites

- Have experience with Markdown. If you are new to Markdown, visit Appendix B.
- Read through Contribute Updates (Non committers) to the Repo

## Outline

- 1\. Create Basic Tutorial Template for Only One Tutorial (Option 1)
- 2\. When to Create a Tutorial Series?
- 3\. Create Basic Tutorial Template in Tutorial Series (Option 2)
- 4\. Checklist for Finalizing a Written Tutorial
- 5\. Tutorial Tree Structure in Repository
- 6\. Download Tutorial Demo Zip Packages
- Summary
- Appendix B: New to Markdown?

## 1\. Create Basic Tutorial Template for Only One Tutorial (Option 1)

Every tutorial should contain at least 9 sections:

~~~markdown
# Title

## Introduction

## Prerequisites

## Outline

- [Concepts](#concepts)
- [Procedure](#procedure)
- [Summary](#summary)
- [Further Reading](#further-reading)
- [Appendix](#appendix)

## Concepts

### Procedure 

Steps required to complete tutorial...

## Summary

## Further Reading

## Appendix
~~~

## 2\. When to Create a Tutorial Series?

If the tutorial spans longer than 9 sections, we recommend the tutorial be separated into multiple sections. The format for these files is different. We suggest you have a file/folder tree structure:

1\. Tutorial Intro File (specify all major prerequisites and an outline of all tutorials in that tutorial series)
2\. Lab/Tutorial Files in which user interacts with HDP/HDF, may also have a tutorial concepts file
3\. Assets Folder (includes any images, datasets, scripts)

Example of **2\. Lab/Tutorial Files** Structure

- Tutorial 1: Concepts (Optional)
- Tutorial 2: Sets up HDP/HDF Environment for their Particular Use Case
- Tutorial 3: Use Data Analytics Engine (ex: hive, storm, spark) to process data

## 3\. Create Basic Tutorial Template in Tutorial Series (Option 2)

Tutorials 1 - 3 in the above example should follow the page structure as indicated below:

~~~markdown
# Tutorial Title

## Introduction

A paragraph that introduces what technologies the user will learn to use in the tutorial to solve the problem for their particular use case.

## Prerequisites

- [Downloaded and installed Hortonworks HDP Sandbox](http://hortonworks.com/products/hortonworks-sandbox/#install)
- Specify time to complete tutorial

## Outline

- [1\. Procedure 1](#1-procedure-1)
- [2\. Procedure 2](#2-procedure-2)
- [3\. Procedure 3](#3-procedure-3)
- [4\. Procedure 4](#4-procedure-4)
- [5\. Procedure 5](#5-procedure-5)
- [Summary](#summary)
- [Further Reading](#further-reading)
- [Appendix](#appendix)

The steps to actually complete the tutorial

### 1\. Procedure 1

Do this

ex: download dataset (shell script)

ex: process data (sql script is an example)

ex: show visual of your step

![picture_of_step1](/assets/tutorial/picture_of_step1.png)

### 2\. Procedure 2

### 3\. Procedure 3

### 4\. Procedure 4

### 5\. Procedure 5

## Summary

Congratulations you've now finished your first tutorial in the series! Include a review of the tools they now know how to use.

## Further Reading

## Appendix

- A
- B
- C
~~~

Once you're done creating the tutorials, you should review the tutorial checklist.

## 4\. Checklist for Finalizing a Written Tutorial

Every tutorial should satisfy this checklist:

- [ ] Tutorial follows our page structure conventions
- [ ] Checked for typos in the tutorial
- [ ] All images are present under assets
- [ ] Any datasets are linked under the `data` folder's README
- [ ] You've successfully tested the tutorial

Therefore, we can guarantee the content in our tutorials will be great!

## 5\. Tutorial Tree Structure in Repository

All tutorials that are built by members of Hortonworks Inc. or the community should go into folder:

~~~bash
tutorials/hortonworks
~~~

Companies who are partners of Hortonworks Inc and build tutorials should place them to folder:

~~~bash
tutorials/partner
~~~

## 6\. Download Tutorial Demo Zip Packages

### Folks interested to Build Tutorial Series (Option 1)

**Example template for Tutorial Series** includes all necessary folders (assets, images, data), tutorial intro file and 1 generic tutorial file that can be copied to acquire the necessary amount of tutorials in your series. You can also create a concepts tutorial since the page structure is similar to the rest of the procedure tutorials.

Download our **Tutorial Series Starter Package**:

~~~bash
wget LINKME(/community/tut-series-demo-template.zip)
~~~

### Folks interested to Build One Tutorial (Option 2)

**Example template for One tutorial** includes all necessary folders

~~~bash
wget LINKME(/community/tut-demo-template.zip)
~~~

## Summary

Important points you learned:

- If you create one tutorial, the basic page structure should include: title, introduction, prerequisites, Outline, Concepts, Procedure, Summary, Further Reading, Appendix

- If you create a tutorial series, the basic file/folder tree structure should include: a tutorial intro file, a generic tutorial procedure file and an assets folder.

- Whether you create a single tutorial or tutorial series, now you are aware of checking that the tutorial satisfies our tutorial checklist.

- You also learned about the overall tree structure of the tutorial repository. If you are a contributor from the community, dump tutorials into the `tutorials/hortonworks` folder. If you are a partner of Hortonworks Inc, dump tutorials into `tutorials/partner`. 

- The Big Data Tutorials community team has two tutorial demo zip packages for folks who want to create one tutorial or a tutorial series.

## Appendix B: New to Markdown?

For quick reference material to get up to speed with Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).