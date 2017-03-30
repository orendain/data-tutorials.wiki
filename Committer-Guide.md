## Introduction

Committers have the responsibility of both committing their own changes as well as properly reviewing and tagging the community's incoming pull requests. This guide will walk you through the different things you'll need to know to keep the repository in tip-top shape.

## Outline

-   [Reviewing Pull Requests](#reviewing-pull-requests)
-   [Adding Tutorial Metadata](#adding-tutorial-metadata)
-   [Converting Tutorials From Markdown To HTML](#converting-tutorials-from-markdown-to-html)

## Reviewing Pull Requests

Before merging a pull request, make sure:

-   Contribution is free of typos and general mistakes
-   The tutorial is under the correct directory path, considering the platform it is meant for
-   All links are working and assets are stored in the tutorials' assets folder

Additionally, make sure to **close related issues** after the merge, citing the pull request.

## Adding Tutorial Metadata

When a new tutorial is contributed, it needs to be tagged with certain metadata for our Markdown-to-HTML build scripts to properly process the file.

The following text should go at the top of each tutorial markdown file.
```
---
title: <The Title of the Tutorial>
tutorial-id: <tutorialId> (e.g. 100, 333, 550)
platform: <platformAndVersion> (e.g. hdp-2.6.0, hdf-2.2.0)
tags: <[taxonomy, tags, separated, by, space]> (e.g. [storm, nifi, hive])
---
```

Here is a filled-out example:
```
---
title: Installing Hortonworks Sandbox With Docker
tutorial-id: 800
platform: hdp-2.6.0
tags: [docker, sandbox]
---
```

## Converting Tutorials From Markdown To HTML

First, make sure you're working with the latest, up-to-date repository changes.

Run the build script, `build_tutorials.sh`, located in the `/builder` directory.

```
cd builder
./build_tutorials.sh
```
This script will run necessary pre-processes routines on tutorial markdown, process and generate tutorial HTML, and finally run post-process routines to assure that asset linking is correct and additional, helpful HTML markup is added.  When this process has finished, all processed tutorials will be found in the `/builder/output/tutorials` directory as HTML files.
