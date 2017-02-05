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
# Tutorial (or Concepts) Title

## Introduction

{Case 1: Follow Paragraph Suggestion if writing a hands-on tutorial}

A paragraph that introduces what technologies the user will learn to use in the tutorial to solve the problem for their particular use case.

{Case 2: Follow Paragraph Suggestion if writing a concepts tutorial}

A paragraph that introduces essential concept keywords necessary for user to get the most out of the tutorial. By the end of the concepts section, the user should be able to define {big-data-tool-name}. Let them know they will be able to explain the process on how to use the technology (in regards to how you are having them use the tool). Let them know they will learn the fundamental knowledge, so it will be easier for them to referring to the actual documentation.

## Prerequisites (Only needed for hands-on tutorials)

- [Downloaded and installed Hortonworks HDP Sandbox](http://hortonworks.com/products/hortonworks-sandbox/#install)
- Specify time to complete tutorial

## Outline

{Each procedure should start with an action verb. Ex: Install, Create, Implement, etc}

- [1\. Procedure 1](#1-procedure-1)
- [2\. Procedure 2](#2-procedure-2)
- [3\. Procedure 3](#3-procedure-3)
- [4\. Procedure 4](#4-procedure-4)
- [5\. Procedure 5](#5-procedure-5)
- [Summary](#summary)
- [Further Reading](#further-reading)
- [Appendix A: Troubleshoot](#appendix-a-troubleshoot)
- [Appendix B: Extra Features](#appendix-b-extra-features)

The steps to actually complete the tutorial

### 1\. Procedure 1

Explanation or Instructions (ex: `inline code field`)

[necessary_link](http://necessary_link)

| Attributes  | Value  |
|:---|---:|
| Attribute_name  | `Regex Expression, file path, etc.` |

![picture_of_step1](/assets/tutorial/picture_of_step1.png)

> Note: Catch users attention about image, command, or key concept

### 2\. Procedure 2

### 3\. Procedure 3

### 4\. Procedure 4

### 5\. Procedure 5

## Summary

Congratulations you've now finished your first tutorial in the series! Include a review of the tools they now know how to use.

## Further Reading

- tutorial does not go as in depth as documentation, so we suggest you include links to all documents you may have utilized to build the tutorial
- [resource_1_name](http://link to resource 1)
- [resource_2_name](http://link to resource 2)

## Appendix A: Troubleshoot

Any issues you may have resolved while figuring out how to build demo in tutorial. Either include possible solutions to issues that may occur or point users to helpful links in case they run into problems.

## Appendix B: Extra Features

Include any other interesting features of the big data tool you are using.

Example: when learning to build a NiFi flow, we included the necessary steps required to process the data. NiFi has an extra feature to add labels to your flow to make it easier to follow.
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

## Summary

Important points you learned:

- If you create one tutorial, the basic page structure should include: title, introduction, prerequisites, Outline, Concepts, Procedure, Summary, Further Reading, Appendix

- If you create a tutorial series, the basic file/folder tree structure should include: a tutorial intro file, a generic tutorial procedure file and an assets folder.

- Whether you create a single tutorial or tutorial series, now you are aware of checking that the tutorial satisfies our tutorial checklist.

## Appendix B: New to Markdown?

For quick reference material to get up to speed with Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).