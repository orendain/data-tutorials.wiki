## Introduction

An overview of specific criteria to follow when writing tutorials, how to download and use our demo tutorial template. We want the community to have the easiest time contributing tutorials.

## Prerequisites

- Have experience with Markdown. If you are new to Markdown, visit Appendix B.
- Read through Contribute Updates (Non committers) to the Repo

## Outline

- 1\. Create Basic Tutorial Template for Only One Tutorial (Case 1)
- 2\. When to Create a Tutorial Series? (Case 2)
- 3\. Create Basic Tutorial Template in Tutorial Series
- 4\. Checklist for Finalizing a Written Tutorial
- 5\. Tutorial Tree Structure in Repository
- 6\. Download Tutorial Demo Zip Packages
- Summary
- Appendix A: New to Markdown?

## 1\. Create Basic Tutorial Template for Only One Tutorial (Case 1)

Every tutorial should contain at least 9 sections (Title, Introduction, Prerequisites, Outline, Concepts, Procedure, Summary, Further Reading and Appendix):

~~~markdown
# Title

## Introduction

## Prerequisites

## Outline

- [Concepts](#concepts)
- [Procedure](#procedure)
- [1\. Procedure 1](#1-procedure-1)
- [2\. Procedure 2](#2-procedure-2)
- [3\. Procedure 3](#3-procedure-3)
- [4\. Procedure 4](#4-procedure-4)
- [5\. Procedure 5](#5-procedure-5)
- [Summary](#summary)
- [Further Reading](#further-reading)

## Concepts

## Procedure 

Steps required to complete tutorial...

### 1\. Procedure 1
### 2\. Procedure 2
### N\. Procedure N

## Summary

## Further Reading

## Appendix
~~~

## 2\. When to Create a Tutorial Series? (Case 2)

If the tutorial spans longer than 9 sections, we recommend the tutorial be separated into multiple sections. The format for these files is different. We suggest you have a file/folder tree structure:

1\. Tutorial Intro File (specify all major prerequisites and an outline of all tutorials in that tutorial series)

2\. Lab/Tutorial Files in which user interacts with HDP/HDF, may also have a tutorial concepts file

3\. Tutorial Folder Tree Structure (images, datasets, scripts go into assets folder)

Example of **1\. Tutorial Intro File** Structure

## 2.1\. Create Tutorial Intro Template File in Tutorial Series 

~~~markdown
# Tutorial Series Title

Compatible with HDP/HDF {version} as of {date}

## Introduction

Brief intro to how the user will learn to use the tool throughout the tutorial series to solve a problem or for particular use case.

## Objectives

Learning outcomes by completing this tutorial series:
- better understand {big_data_tool_name} fundamental concepts

## Prerequisites

Required hardware or software needed for tutorial series
- Hortonworks HDP Sandbox
- Windows 10 Users make sure to have bash shell installed

## Tutorial Series Outline

Outline of what will be learned in each tutorial of the series.

{Suggestion: A good flow for tutorial structure is to have the Tutorial 1 be the setup of the environment for the tool. Tutorial 2 and onward are for different data processing. You can also have a Tutorial after Tutorial 2 that builds an application by using the data that was processed on the backend.}

**{Tutorial_name_1}** - Set Up Environment for Your Big Data Tool

**{Tutorial_name_2}** - Perform a particular feature of Big Data Tool to do data processing

**{Tutorial_name_3}** - Perform a another feature of Big Data Tool

...

**{Tutorial_name_N}** - Maybe you want to Deploy the enriched data to a web application
~~~

Example of **2\. Lab/Tutorial Files** Structure

- Tutorial 1: Concepts (Optional)
- Tutorial 2: Sets up HDP/HDF Environment for their Particular Use Case
- Tutorial 3: Use Data Analytics Engine (ex: hive, storm, spark) to process data

## 2.2\. Create Basic Tutorial Template in Tutorial Series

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

![picture_of_step1](/assets/picture_of_step1.png)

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

## 2.3 Tutorial Folder Tree Structure

Example of **3\. Tutorial Folder** Tree Structure

You should be familiar with the tree structure for a tutorial folder because that affects the images, links to your scripts and datasets working correctly in the tutorial. Ultimately, the tutorial directory tree structure can break your tutorial if used incorrectly.

When you create a new tutorial, follow our tree structure: 

~~~bash
 |-- your-new-tutorial
                    |-- new-tut-intro.md
                    |-- new-tut-1.md
                    |-- new-tut-2.md
                    |-- more-tutorials...
                    |-- new-tut-N.md
                        |-- assets
                            |-- randomly-named-image.jpg
                            |-- worldly-data-set.zip
                            |-- automation.sh
~~~

Once you finished writing your tutorial and everything functions correctly, depending on your tool HDP2.5, HDF or crossplatform, you should place your tutorial into either `hdp-2.5`, `hdf`, `crossplatform` folder. All three of these folders are located in `/big-data-tutorials/hortonworks/`. Refer to example `your-new-tutorial` folder:

~~~bash
/big-data-tutorials
|-- tutorials
    |
    |-- hortonworks
        |
        |-- hdp
            |--hpd-2.5
                |-- your-new-tutorial
                    |-- new-tut-intro.md
                    |-- new-tut-1.md
                    |-- new-tut-2.md
                    |-- more-tutorials...
                    |-- new-tut-N.md
                        |-- assets
                            |-- randomly-named-image.jpg
                            |-- worldly-data-set.zip
                            |-- automation.sh
        |-- hdf (like hdp directory)
        |-- crossplatform (like hdp directory)
    |-- partners (like hortonworks directory)
    |-- community (like hortonworks directory)
|-- README.md
~~~

Once you're done creating the tutorials, you should review the tutorial checklist.

## 4\. Checklist for Finalizing a Written Tutorial

Every tutorial should satisfy this checklist:

- [ ] Tutorial follows our page structure conventions
- [ ] Checked for typos, broken links, missing images in the tutorial
- [ ] All images, datasets, scripts are present under assets
- [ ] You've successfully tested the tutorial

Therefore, we can guarantee the content in our tutorials will be great!

## Summary

Important points you learned:

- If you create one tutorial, the basic page structure should include: title, introduction, prerequisites, Outline, Concepts, Procedure, Summary, Further Reading, Appendix

- If you create a tutorial series, the basic file/folder tree structure should include: a tutorial intro file, a generic tutorial procedure file and an assets folder.

- Every tutorial should follow our tutorial folder tree structure to prevent broken links to your datasets, scripts and images. Therefore, users can smoothly go through your tutorial.

- Whether you create a single tutorial or tutorial series, now you are aware of checking that the tutorial satisfies our tutorial checklist.

## Appendix A: New to Markdown?

For quick reference material to get up to speed with Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).